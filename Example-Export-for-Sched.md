Produce csv files for import into [Sched](https://sched.com/)

```ruby
#!/usr/bin/env ruby
# encoding: utf-8

require "set"
require "csv"
require "taxpub"
require "nokogiri"
require "byebug"
require "active_support/all"
require "rest_client"
require "namae"

class TaxPubTdwg

  SPLIT_BY = %r{
    [–|&+/;]|
    \s+-\s+|
    \s+a\.\s+|
    \b(?i:and|et|with|per)\s+|
    \b(?i:in\s+part(\s+by)?)\s*\b|
    \b(?i:or)\s+
  }x

  STRIP_OUT = %r{
    (?i:\,\s+Director\,\s+COINAtlantic\s+Secretariat)
  }x

  SPEAKER_BLACKLIST = %r{
    (?i:discussion)|
    (?i:organizer)
  }x

  Namae.options[:prefer_comma_as_separator] = true
  Namae.options[:separator] = SPLIT_BY

  def initialize
    @sessions_file = "/Users/dshorthouse/Desktop/sched-sessions-tdwg2017.csv"
    @speakers_file = "/Users/dshorthouse/Desktop/sched-speakers-tdwg2017.csv"
    @authors_file = "/Users/dshorthouse/Desktop/sched-authors-tdwg2017.csv"

    @speakers = Set.new
    @authors = Set.new
    @sessions = Set.new

    @url = "https://tdwgproceedings.pensoft.net"
    @tp = TaxPub.new
  end

  def launch
    articles_p1 = Nokogiri::HTML(open(@url + "/articles"))
    scrape(articles_p1)

    articles_p1.xpath("//*/div[@class='nav_border']//*[@class='selectPage noMargin']/a").each do |link|
      next if !link.has_attribute?("href")
      next_page = Nokogiri::HTML(open(@url + link.attr("href")))
      scrape(next_page)
    end
  end

  def trans_down(name)
    I18n.transliterate(name).downcase.strip
  end

  def presenting_author_clean(author, bin = [])
    match = author.gsub(STRIP_OUT, '').match(/(.*\S+\s\S+),\s?(\S+\s\S+.*)/)
    if match
      bin << match[2]
      presenting_author_clean(match[1], bin)
    else
      bin << author.gsub(STRIP_OUT, '')
    end
    bin
  end

  def scrape(page)
    page.xpath("//*/a[@title='XML']").each do |link|
      puts link.attr("href")
      @tp.url = @url + link.attr("href")
      @tp.parse

      @authors.merge(@tp.authors)

      speakers = []
      if (@tp.presenting_author =~ SPEAKER_BLACKLIST).nil?
        cleaned_speakers = presenting_author_clean(@tp.presenting_author).join("; ")
        parsed_speakers = Namae.parse(cleaned_speakers)
        parsed_speakers.each do |parsed_speaker|
          speaking = @tp.authors.select {|k|
            parsed_author = Namae::Name.parse(k[:fullname])
            trans_down(parsed_author.given.split[0]) == trans_down(parsed_speaker.given.split[0]) &&
            trans_down(parsed_author.family) == trans_down(parsed_speaker.family)
          }.first
          byebug if !speaking.is_a?(Hash)
          fullname = Namae::Name.parse(speaking[:fullname])
          speaking[:given] = fullname.given.split[0]
          speaking[:surname] = fullname.family
          speaking[:fullname] = [fullname.given.split[0], fullname.family].join(" ")
          speakers << speaking
        end
        @speakers.merge(speakers)
      end

      @sessions.add({
        id: @tp.doi.split(".").last,
        title: @tp.title,
        description: @tp.doi,
        speakers: speakers.map{|f| f[:fullname]}.reverse.join(", "),
        track: @tp.conference_part,
        keywords: @tp.keywords.join(", ")
      })
    end 
  end

  def export_authors
    puts "Writing authors export..."
    CSV.open(@authors_file, 'w') do |csv|
      csv << [
        "Surname",
        "Given",
        "Name",
        "Email Address",
        "Company",
        "Website URL"
      ]
      @authors.each do |author|
        csv << [
          author[:surname],
          author[:given],
          author[:fullname],
          author[:email],
          author[:affiliations].join(", "),
          author[:orcid]
        ]
      end
    end
  end

  def export_speakers
    puts "Writing speakers export..."
    CSV.open(@speakers_file, 'w') do |csv|
      csv << [
        "Name",
        "Email Address",
        "Password",
        "Company",
        "Position",
        "Location",
        "Bio/Description",
        "Website URL"
      ]
      @speakers.each do |speaker|
        csv << [
          speaker[:fullname],
          speaker[:email],
          "",
          speaker[:affiliations].join(", "),
          "",
          "",
          "",
          speaker[:orcid]]
      end
    end
  end

  def export_sessions
    puts "Writing sessions export..."
    CSV.open(@sessions_file, 'w') do |csv|
      csv << [
        "ID",
        "Title",
        "Published?",
        "Start Date & Time",
        "End Date & Time",
        "Type/Track",
        "Sub-type",
        "Capacity",
        "Description",
        "Speakers"
      ]
      @sessions.each do |session|
        csv << [
          session[:id],
          session[:title],
          "Y",
          "",
          "",
          session[:track],
          "",
          "",
          session[:description],
          session[:speakers]
        ]
      end
    end
  end

end

scraper = TaxPubTdwg.new
scraper.launch
scraper.export_authors
scraper.export_speakers
scraper.export_sessions
```