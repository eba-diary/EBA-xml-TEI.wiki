### Tagging Instructions

1. Go to the relevant Basecamp folder and download .txt file of the letter/document you are going to encode.  Open in Sublime or BBEdit.

2. ‘Save As’ .xml with same filename

3. open in Sublime or BBEdit

4. Codebook tagsets for structure and content are here: 

## TAGS FOR STRUCTURAL MARKUP

_For TEI Header tags, see ‘Overview of Structure of TEI Document’ below._

**TEI Tag & Definition                         **Text Example

* Page
Put at the end of the page.                     <pb n="1">

* Individual diary entry 
Each entry has the unique xml:id of 
EBAYYYYMMDD and @type=”entry”                   <div xml:id="EBA18891212" type="entry">

* Paragraph Markup 
individual paragraphs. The title is 
considered a paragraph. 
<--!Where a paragraph runs across pages, 
end it on page #a and open/continue it 
on page #b.>
                                                <p> </p>
Title
The title generally consists of the date, perhaps date byline, location and perhaps mileage traveled (see measurement, below)
<p><title><placeName ref="#Paris">Paris</placeName>. <date when="1889-12-01">December 1st. 1889</date>.</title></p>



TAGS FOR CONTENT/CONTEXTUAL MARKUP
placeName An absolute or relative place name. We use this to tag most geographic names.
Use for streets, towns, cities countries, rivers, oceans etc
Find standardized name here:
https://www.getty.edu/research/tools/vocabularies/tgn/
<placeName ref="#Abingdon">Abingdon</placeName>

<placeName ref="Nile_River">Nile</placeName>


persName For people. We tease out the distinction between real and fictional in our prosopography lists and entries for the Site Index. (see below). 
Note for @ref: include “” and #. 
The XML:ID is “#Lastname_Firstname” or “#Lastname_Firstname_Title” or 
“#Lastname_Title” 
So: “#Davis_Theodore”
<persName ref="#Andrews_Emma">Mrs Emma B. Andrews</persName> 
<persName ref="#Buttles_Jeanette">Nettie</persName> 
<persName ref="#Weigall_Arthur">the Inspector</persName> 
<persName ref="#Doge_F">Doge Foscari</persName> 
His <persName ref="#Sawtell_Mrs">wife </persName>
orgName
Family names, Companies

<orgName xml:id="Drovers">the Drovers</orgName>

<orgName xml:id="Valpys">the Valpys</orgName>
Dates       Used in titles, dates within text, and within letters.
<date when="1821-10-31">October 31 <hi rend="superscript">st</hi> 1821.</date> 

<date when="1822-10">October</date> [you can code just the date/year or just the year; use the same order format] 

<date when="1717">1717</date>

<date when="1902-12-14">Third Sunday in Advent. Dec. 14.</date> 

<date when="-0100">100 BC</date> 

Name       Details the name of a vessel, ship, man-made building (eg hotel), monument, animal, event
<name type="vessel" ref=”#Sethi”>Sethi</name>

<name type="hotel" ref=”#Shepheards_Hotel”>Shepheards</name>

<name type="animal" ref="#Toby_pet">Toby</name>

<name type="event" ref="#distinctid">name of an event</name>

<name type=“play” ref="#distinctid">name of play</name>

<name type=“book” ref="#distinctid">name of book</name>
 Addresses (for letters)
<p><address rend="embossed">                     <addrLine>Telephone 4949 Mayfair</addrLine>                 </address></p>             <p><address rend="embossed">                     <addrLine>52, Jermyn Street, S.W.</addrLine>                 </address></p>




Uncertainty and error
<unclear>Theodore</unclear> 

<sic>2. October</sic> (when date is obviously wrong)
Measurements 
For anything presented in measurements and quantities eg money. This takes several attributes, but in most cases what we really need is the @type attribute.
 We can add @unit, @quantity, and @commodity to this, but the @type attribute should be sufficient for our purposes. If we want to expand on this quantity information later, we can search for these tags and elaborate on them.
<measure type="currency">one hundred pounds</measure>

<measure type=“distance”>15 miles</measure>
Botany (Flora)       Here's how to code the named plants important in EBA's worlds, and document them for the site index

<rs type="plant" ref=“#daisy>daisy</rs>
textual features
 <hi rend="underline">coli cystitis</hi>
<hi rend="superscript">st</hi>



Overview of structure of TEI document

<?xml version="1.0" encoding="UTF-8"?> <?xml-model href="http://www.tei-c.org/release/xml/tei/custom/schema/relaxng/tei_all.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?> <?xml-model href="http://www.tei-c.org/release/xml/tei/custom/schema/relaxng/tei_all.rng" type="application/xml" 	schematypens="http://purl.oclc.org/dsdl/schematron"?> <TEI xmlns="http://www.tei-c.org/ns/1.0"> 	<teiHeader> 		<fileDesc> 			<titleStmt> 				<title>Insert document title here</title> 				<author> 					<persName ref="">Insert author name here</persName> 				</author> 				<editor> 					<persName ref="">Insert editor name here</persName> 				</editor> 				<respStmt> 					<resp>Insert name of project responsible for transcription</resp> 					<persName ref="">Insert name of project lead here</persName> 				</respStmt> 			</titleStmt> 			<publicationStmt> 				<publisher>Insert publisher here</publisher> 				<address> 					<addrLine></addrLine> 				</address> 				<availability> 					<licence target="">Insert copyright data here</licence> 				</availability> 				<date when="">Insert date here</date> 				<distributor>Insert distributor name here</distributor> 			</publicationStmt> 			<notesStmt> 				<note></note> 			</notesStmt> 			<sourceDesc> 				<bibl> 					<title>Insert bibliographic information here</title> 					<author> 						<persName ref=""></persName> 					</author> 					<orgName ref=""></orgName> 					<address> 						<addrLine></addrLine> 					</address> 				</bibl> 			</sourceDesc> 		</fileDesc> 		<encodingDesc> 			<projectDesc> 				<p>Insert project here</p> 			</projectDesc> 		</encodingDesc> 		<profileDesc> 			<particDesc> 				<listPerson>Insert project participants here 					<person role=""> 						<persName ref=""></persName> 						<affiliation></affiliation> 						<occupation></occupation> 						<listEvent> 							<event> 								<p></p> 							</event> 						</listEvent> 					</person> 					<person role=""> 						<persName ref=""></persName> 						<affiliation></affiliation> 						<occupation></occupation> 						<listEvent> 							<event> 								<p></p> 							</event> 						</listEvent> 					</person> 					<!-- Repeat as necessary adding new team member -->  				</listPerson> 			</particDesc> 		</profileDesc> 		<revisionDesc> 			<change when="" who=""> 				<p>Insert date of last edit, description of edit, person responsible here</p> 				<!-- Repeat as necessary, most recent at the top --> 			</change> 		</revisionDesc> 	</teiHeader> 	<text> 		<body>Insert body of text here
                 </body>
          <text>
</TEI>
