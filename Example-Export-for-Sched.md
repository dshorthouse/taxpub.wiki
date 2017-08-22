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
require "fileutils"
require "open-uri"
require "yaml"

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
    (?i:\,\s+Director\,\s+COINAtlantic\s+Secretariat)|
    (?i:\s+\(Stockholm\s+University\s+Library\))|
    (?i:\s+is\s+a\s+research\s+engineer\s+at\s+the\s+University\s+Cote\s+d'Azur,\s+France.\s+His\s+research\s+topics\s+notably\s+concern\s+the\s+integration\s+and\s+federation\s+of\s+heterogeneous\s+data\s+sources\s+using\s+Semantic\s+Web\s+ontologies,\s+and\s+their\s+publication\s+in\s+the\s+Web\s+of\s+Data.)|
    (?i:\s+is\s+a\s+research\s+engineer\s+at\s+the\s+National\s+Museum\s+of\s+Natural\s+history\s+in\s+France.\s+He\s+is\s+responsible\s+for\s+the\s+French\s+national\s+taxonomic\s+register\s+for\s+fauna,\s+flora\s+and\s+fungus\s+\(named\s+TAXREF\)\s+and\s+the\s+knowledge\s+database\s+associated\s+with\s+this\s+taxonomic\s+register\s+\(status,\s+biological\s+interactions,\s+etc\).)|
    (?i:Max\s+Planck\s+Institute\s+for\s+Marine\s+Microbiology,\s+)|
    (?i:Microbial\s+Genomics\s+and\s+Bioinformatics\s+Research\s+Group)|
    (?i:,\s+Natural\s+History\s+Museum\s+London)|
    (?i:,\s+Moderator)|
    (?i:\s+on\s+behalf\s+CIOOS\s+Task\s+Team\s+and\s+associated\s+project\s+team\s+participants)
  }x

  SPEAKER_BLACKLIST = %r{
    (?i:discussion)|
    (?i:organizer)
  }x

  STRING_SUBS = {
    'Vignes Lebbe' => 'Vignes-Lebbe',
    'Franck MICHEL' => 'Franck Michel; ',
    'Olivier GARGOMINY' => 'Gargominy Olivier'
  }

  Namae.options[:prefer_comma_as_separator] = true
  Namae.options[:separator] = SPLIT_BY

  def initialize
    @sessions_file = "outputs/sched-sessions-tdwg2017.csv"
    @speakers_file = "outputs/sched-speakers-tdwg2017.csv"
    @authors_file = "outputs/sched-authors-tdwg2017.csv"
    @pdf_dir = "outputs/TDWG_PDFs/"
    @xml_dir = "outputs/TDWG_XMLs/"

    unless File.directory?(@pdf_dir)
      FileUtils.mkdir_p(@pdf_dir)
    end

    unless File.directory?(@xml_dir)
      FileUtils.mkdir_p(@xml_dir)
    end

    @speakers = Set.new
    @authors = Set.new
    @sessions = Set.new
    @pdf_urls = []
    @xml_urls = []

    @url = "https://tdwgproceedings.pensoft.net"
    @tp = TaxPub.new

    @counter = 0
  end

  def populate_sessions
    Dir['sessions/*'].each do |file_name|
      next if File.directory? file_name
      session = YAML.load_file(file_name)

      @sessions.add({
        id: File.basename(file_name).split(".")[0],
        title: session["title"],
        description: nil,
        speakers: nil,
        moderators: session["organizer"],
        track: session["track"],
        keywords: nil,
        venue: session["venue"],
        start_date_time: session["start_date_time"],
        end_date_time: session["end_date_time"]
      })
    end
  end

  def populate_submissions
    (0..15).each do |id|
      path = "/browse_journal_articles.php?journal_name=tdwgproceedings&journal_id=63&p=" + id.to_s
      page = Nokogiri::HTML(open(@url + path))
      scrape(page)
    end
  end

  def trans_down(name)
    I18n.transliterate(name).downcase.strip
  end

  def presenting_author_clean(author, bin = [])
    match = author.gsub(STRIP_OUT, '')
                  .gsub(/#{STRING_SUBS.keys.join('|')}/) { |match| STRING_SUBS[match] }
                  .match(/(.*\S+\s\S+),\s?(\S+\s\S+.*)/)
    if match
      bin << match[2]
      presenting_author_clean(match[1], bin)
    else
      bin << author.gsub(STRIP_OUT, '')
                   .gsub(/#{STRING_SUBS.keys.join('|')}/) { |match| STRING_SUBS[match] }
    end
    bin
  end

  def scrape(page)
    pdf_links = page.css("a").select{|link| link['class'] == "browse_button" && link.text == "PDF"}
    pdf_links.each{ |link| @pdf_urls << @url + link['href'] }

    xml_links = page.css("a").select{|link| link['class'] == "browse_button" && link.text == "XML"}
    xml_links.each{ |link| @xml_urls << @url + link['href'] }

    page.xpath("//*/a[@title='XML']").each do |link|
      puts link.attr("href").split("/")[2].to_s + " ... " + (@counter += 1).to_s
      @tp.url = @url + link.attr("href")
      @tp.parse

      @authors.merge(@tp.authors)

      speakers = []
      if (@tp.conference[:presenter] =~ SPEAKER_BLACKLIST).nil?
        cleaned_speakers = presenting_author_clean(@tp.conference[:presenter]).join("; ")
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
          #speaking[:fullname] = [fullname.given.split[0], fullname.family].join(" ")
          speakers << speaking
        end
        @speakers.merge(speakers)
      end

      @sessions.add({
        id: @tp.doi.split(".").last,
        title: @tp.title,
        description: @tp.doi,
        speakers: speakers.map{|f| f[:fullname]}.reverse.join(", "),
        moderators: nil,
        track: @tp.conference[:session],
        keywords: @tp.keywords.join(", "),
        venue: nil,
        start_date_time: nil,
        end_date_time: nil
      })
    end 
  end

  def download_pdfs
    puts "Downloading PDFs..."
    pdf_counter = @counter.dup
    @pdf_urls.each do |url|
      id = url.match(/[0-9]{5,}/)[0]
      puts id.to_s + " ... " + pdf_counter.to_s
      open(File.join(@pdf_dir, id) + ".pdf", 'wb') do |file|
        file << open(url).read
      end
      pdf_counter -= 1
    end
  end

  def download_xmls
    puts "Downloading XMLs..."
    xml_counter = @counter.dup
    @xml_urls.each do |url|
      id = url.match(/[0-9]{5,}/)[0]
      puts id.to_s + " ... " + xml_counter.to_s
      open(File.join(@xml_dir, id) + ".xml", 'wb') do |file|
        file << open(url).read
      end
      xml_counter -= 1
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
        "Bio/Description"
      ]
      @speakers.each do |speaker|
        csv << [
          speaker[:fullname],
          speaker[:email],
          nil,
          speaker[:affiliations].join(", "),
          nil,
          nil,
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
        "Speakers",
        "Moderators",
        "Artists",
        "Sponsors",
        "Exhibitors",
        "Volunteers",
        "Venue"
      ]
      @sessions.each do |session|
        csv << [
          session[:id],
          session[:title],
          "Y",
          session[:start_date_time],
          session[:end_date_time],
          session[:track],
          nil,
          nil,
          session[:description],
          session[:speakers],
          session[:moderators],
          nil,
          nil,
          nil,
          nil,
          session[:venue]
        ]
      end
    end
  end

end

scraper = TaxPubTdwg.new
scraper.populate_sessions
scraper.populate_submissions
scraper.export_authors
scraper.export_speakers
scraper.export_sessions
scraper.download_pdfs
scraper.download_xmls
```