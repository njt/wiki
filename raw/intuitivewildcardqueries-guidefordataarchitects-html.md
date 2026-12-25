---
url: https://developforperformance.com/IntuitiveWildcardQueries_GuideForDataArchitects.html
date_fetched: 2026-12-25
---

Intuitive wildcard-driven queries for scalable semistructured data 

♦ 

 Data architect’s guide

**What’s here: An overview of innovation, maybe useful, that’s been censored.**

It’s hard to find a discussion of data science innovations beyond the context of machine learning. Yet machine learning systems can act far from perfect, and there are real data needs that require reliable, repeatable solutions. Those solutions are the coded kind.

The situation is unfortunate but unsurprising. The publications that cover data science topics are funded by organizations invested primarily in machine learning systems.

Case in point: I’ve spent more than a month trying to find a home for the discussion that follows and submitted it multiple times to publications that seem most fitting, only to end up making it known only on my own little website. I have yet to receive so much as a terse explantion as to why it gets rejected. Why would those who’ve reviewed it have nothing to say?

That’s not all.  What to make of the fact that Stack Overflow, the developer community’s resource for answers, *also* is owned by machine learning investors?  A new method that answers a long-standing question gets immediately expunged from that site.

As for other outlets, after trying first-hand, I can assure you that there’s no hope of getting an original idea for semistructured data queries published, at any foreseeable time, on sites whose usual topic is the latest updates to programming language standards, on sites whose material is authored by one developer or a few specific individuals, or on sites busy with ads or other irrelevancies. No newsletter has made mention of the range of methods discussed below. There might as well be a roadblock in every direction.

The overall effect is censorship targeting the innovations developers need.

You may or may not feel that the discussion below represents a breakthrough for working with semistructured data.  What’s more significant is that *all* innovations – though some may indeed be breakthroughs – have no pathway for reaching the technical community unless they favor machine learning.  It’s not as though there’s no room left for innovation, or for improvement generally, in the larger fields of data architecture or software development.

What room for improvement?  There are boundless examples, but let’s focus for a moment on software familiar to everyone: word processing.  The design of a full-featured WYSIWYG equation editor that interacts smoothly with any documents relevant to mathematics *could* became the focus of a capable developer.  That design would be almost entirely a matter of human-centered common sense.

Such an equation editor shouldn’t be that much of a challenge. I think the trouble is that no one working on word processors has yet gotten enough focus on such a design to make it happen. Similar trouble applies to integration of documents with MusicXML, CADML, or simple code syntax highlighting. To implement word processing integrations like these, machine learning systems certainly might help solve a few coding challenges. But as of late 2026, after two decades of astronomical dollar investments in machine learning, a user interface for humans remains coded most effectively by humans, or with humans in the loop every step of the way.

Machine learning is a field of its own with limited scope.  We need *people* in order to make the most of machine learning systems – and it’s systems that serve people, not the other way around.  How many useful innovations, with documentation, testing, and demos available now, are neglected thanks to lack of innovator access to online publications?  Since we can answer that question only via the publications we know, there’s no way to find out just what we’re all missing.

**Intuitive wildcard-driven queries for scalable semistructured data**

Easy-to-use wildcard-driven methods for searching and querying semistructured content, such as JSON, XML, CSV, or natural language (e.g. bibiographical references) share parameters, returned data types, underlying algorithms, and performance beatable only with a structured schema. The methods support a scalability strategy that – with thoughtful data architecture – can extend usable performance to virtual address space scale. Documentation that also covers tokenset search, basic content search, slicing, copying, and more, can help simplify development of custom semistructured data solutions.

Kirk J Krauss ∙ 15 min read

December 23, 2026


Wildcard symbol bump mapping applied via GNU Image Manipulation Program 3.2.8

**Targeted wildcard search**

Finding specific data items within semistructured content, such as JSON, XML, CSV, or human-generated tables or lists, has typically involved brittle loop-based logic or sophisticated regular expressions. Wildcard search methods factor out loop logic in exchange for a href="FastUtf8.html#DeclarativeQueries">declarative functionality. Regular expressions also are declarative but require relatively complex internal proessing for many data matching possibilities beyond wildcards. A wildcard-based query can be far more understandable to more people than an equivalent regular expression, and it can operate more efficiently too.

The concept of a search through content for a match on pattern that contains wildcards isn’t new. Many software applications provide such a search, which allows for a ‘*’ wildcard to match any number of characters (in ASCII) or code points (in UTF-8 or other encodings). A ‘?’ wildcard can match just one code point.

A targeted wildcard search method, available now to be callable by code, goes further. When the method finds a match on a given search pattern, it returns more than just the locations of the beginning and ending of the overall match. It also returns the locations of matches on zeroth and last ‘*’ wildcards within the search pattern.

*Example based on a few MLA-style references:*

Capote, Truman. Breakfast at Tiffany's: A Short Novel and Three Stories. Random House, 1958.

Capote, Truman. In Cold Blood. Random House, 1965.

Capote, Truman. Other Voices, Other Rooms. Random House, 1948.

Hellman, Lillian. The Children's Hour. 1934. Famous American Plays of the 1930s, edited by Harold Clurman, Dell, 1959.

Hellman, Lillian. Toys in the Attic: A New Play. Random House, 1960.

McCullers, Carson. The Heart Is a Lonely Hunter. Houghton Mifflin, 1940.

McCullers, Carson. The Member of the Wedding. Houghton Mifflin, 1946.

McCullers, Carson. Clock Without Hands. Houghton Mifflin, 1961.

Williams, Tennessee. The Glass Menagerie. Tennessee Williams: Plays 1937 through 1955, edited by Mel Gussow and Kenneth Holditch, Library of America, 2000, pp. 217-331.

Williams, Tennessee. "The Night of the Iguana." Three by Tennessee, edited by Darvin Kane, Signet, 1976, pp. 1-122.

Suppose we’re searching for the title of a book by an author whose last name matches “mccullers” and we have a set of MLA citations, in English, to search. We can find a title based on the last wildcard of a search pattern expressed this way:


*In this example, the author’s last name and first name, along with the book title and the preceding newline code point, comprise an overall match.  The zeroth and last code point locations of that overall match are highlighted in green.  If the entire MLA entry had been the content sought, instead of just the book title, then the newline code point (which occupies a single byte) can be elided by incrementing the zeroth code point location prior to constructing a slice.  The method finds both the locations corresponding to the overall match and the locations corresponding to the text portions highlighted in purple.*

*The Heart Is a Lonely Hunter*in the above example, then you can tack on another ‘*’ wildcard and a ‘\n’ (newline) code point, at the end of the search pattern, so as to construct a slice based on the zeroth and last code points of the overall match.

**Vectorized wildcard search: tracking all the matches**

Imagine a search pattern that includes a set of ‘*’ wildcards that you can pass to a method that populates a vector of matches – one vector entry for each wildcard.  When the method finds an overall match, your code can access the chunks of content that match those wildcards, *within* that overall match, by looking up locations of the beginning and ending code points for each match of your choice.  This is made possible because the method has populated the vector with those locations.  The zeroth match on a ‘*’ wildcard, within the vector, comprises the beginning and ending locations of the text corresponding to the leftmost wildcard within your search pattern.  The next match in the vector corresponds to the next ‘*’ wildcard.  And so on.

You don’t have to just imagine it.  Your code can call the vectorized wildcard search method to perform a case-insensitive overall match on a search pattern that includes any fields of match-making interest.  You *don’t* “wildcard out” those fields since you want your code to find them as part of the overall match.  But the search pattern can include ‘*’ wildcards for any of the other fields.  When the method finds a match on the overall pattern, it populates a MatchVector structure to track the individual matches found for each ‘*’ wildcard in the search pattern.

For example, if your records look like lines formatted this way: [age, surname, given name, address, ...]

100, ginsberg, allen, 170, east 2nd street, new york, ny, 10003, usa

...then your search pattern can have wildcards between every comma except for those fields you want to match: "\n*, *, *, *, *, New York, NY, *, *, USA," – and when an overall match is found, the zeroth MatchVector element will be a pair of corresponding locations within the content.  These are the locations of the beginning and ending code points of the age field’s value for that match.  (Allen Ginsberg would be age 100 this year.)  The fourth (zero-based) MatchVector element will get you the street name.  The method will search until it finds an overall match on the pattern, or if there are no matches it will indicate that condition.  An alternate search pattern – one that *includes* the street name for a match – could single out the age of a resident whose home is on a particular street:

"\n*, *, *, *, E* 2nd St*, New York, NY, *, *, USA,"

Given a match on this pattern, your code could extract just the zeroth MatchVector element, to get the age. Given a list that includes the residents of particular streets in a city, you can easily code a loop to determine the average age of residents of a chosen street.

**Wild select queries**

A wildcard-driven query method for hierarchical data, such as JSON or XML, also available now, involves a depth-first search wrapped around a vectorized wildcard search. The result: a declarative query that acts like a basic SQL SELECT statement with FROM, WHERE, JOIN, and ORDER BY clauses. Results for C++ code take the form of a std::set of MatchVector containers.

Invoking the wild select method is like invoking most any wildcard search: your code passes in a search pattern that contains wildcards. There’s also an integer parameter to choose a level, within the hierarchy, at which tags become associated with values. The resulting query for hierarchical data outperforms the fastest equivalent regular expression solution and is much more intuitive to set up.

*Example based on XML:*

  <?xml version=1.0>

<generation>

<lost>

<entry><surname>Crane</surname><dob>7-21-1899</dob><city>Garrettsville</city><state>OH</state></entry>

<entry><surname>Cummings</surname><dob>10-14-1894</dob><city>Cambridge</city><state>MA</state></entry>


...the entries for lost generation authors continue...


</lost>

<silent>

<entry><surname>Ashbery</surname><dob>7-28-1927</dob><city>Rochester</city><state>NY</state></entry>

<entry><surname>Bremser</surname><dob>5-22-1934</dob><city>Jersey City</city><state>NJ</state></entry>


...the entries for silent generation authors continue...


</silent>

</generation>

A successful query that will select the New Jersey born authors of the silent generation will quickly rule out the entire portion of the content within the <lost> and </lost> tags. For each slice within the <silent> and <entry> – </entry> hierarchy, it will perform a case-insensitive comparison of the value within <state> and </state> tags for a match against “NJ” – with no custom loop or compare logic. It will instead rely on a declarative expression passed to the routine.

*Wild select query:*

<generation>*<silent>*<entry>*<surname>*</surname>*<dob>*</dob>*

<state>nj</state>*</entry>*</silent>*</generation>

Just how much is in common between an SQL SELECT statement, applied to a relational database, and a query described with wildcards and an integer level, applied to a semistructured data set? Here’s what SQL syntax for a similar query might look like.

As we put together our wildcard-based query, we choose outer wildcards that map to outer levels of the hierarchy.

The level at which tags are associated with values is within the <entry> ... </entry> tags. The method counts the ‘*’ wildcards corresponding to each level of the hierarchy – from 0 to 2 in this example – from each end of the search pattern. This leaves the central portion of the pattern to be matched against any portions of the XML content to be found at that level, within the path that has matched those outer ‘*’ wildcards.

For each of those entries, we’re seeking matches on two ‘*’ wildcards.

The equivalent of a WHERE clause, in this example, limits the matches to the state of New Jersey.

Putting it all together, our query traverses the XML hierarchy until it reaches the level at which it populates the result set with vectors containing the matches on the inner ‘*’ wildcards.

**Tokenset search and basic content search**

For mixed-language content, mixed-language delimiters may be appropriate.  The approach to consider, when content separation or slicing can be driven by more than just one delimiter, is *tokenset search*.  It’s a method of choice for mixed-language content delimited by mixed-language code points.

Suppose you’ve got a document written in a mix of languages including English and Japanese.  English sentences are delimited by the Latin period (‘ . ’), and Japanese sentences are delimited by the *kuten* (‘ 。’).  The tokenset search concept is utterly simple: search the document for any of the delimiters in the set.  Then separate the content, or construct a slice, accordingly.  The difference between this concept and conventional string tokenization is that more than one code point may serve as a delimiter – yet only one pass through the document is needed to find a match on one of the delimiters in the set.

Would *delimiterset search* be a more correct term?  Perhaps it can serve, but it isn’t technically complete.  A concise but complete name for the concept might be “tokenize the specified content based on any of the delimiters in the specified set.”  If we consider “tokenset” a portmanteau of that verbiage, then it’s an adequate term.  Besides, it fits the common definition of a token as something serving as an indication of something else, a sign.  The meaning of the term “tokenization” is something all developers can agree on; whether a token itself is a delimiter or a delimited piece of content would seem at least somewhat dependent on context.

As for basic content search, standard string functionality for most any programming language already includes it, but for mature languages like C++, the standards can fall short of covering case-insensitive matching on the bicameral content to be found across the datasphere. As with targeted wildcard search and tokenset search, correctness and performance are optimal for UTF-8 when the search method is UTF-8-specific and when case folding happens on an as-needed basis, rather than as an up-front conversion of a whole swath of content.

**Combining tactics**

The methods discussed above are implemented as members of a C++ class named FastUtf8::Uniseries. You can download four source code files from the FastUtf8 repository to work with the methods:

- casemappings.cpp – arrays of mappings for case folding
- casemappings.h – declarations for those arrays
- fastutf8.cpp – Uniseries class implementation with all supporting functions
- fastutf8.h – the header to include

Here’s an example from demo code that can extract an author name, by title, from the MLA-style references of the first semistructured data example above. The tokenset search and targeted wildcard search methods work in tandem to find the match. No loops are coded here: the targeted wildcard search returns locations, within the references, used to extract slices. Those slices are output in typical name order – e.g., “Carson McCullers” – after just two calls to the Uniseries methods ::casepFindWild() for case-insensitive targeted wildcard search and ::pFindToken() for tokenset search.

*Listing One*

```
// Given a title and a list of MLA-style references, performs a case-
// insensitive search and extracts the name of the author corresponding to 
// any first match.
//
FastUtf8::Uniseries FetchAuthorByTitleUsingFastUtf8Uniseries(
                      uint8_t *puzTitle, uint8_t *puzReferences)
{
   FastUtf8::Uniseries sReferences(puzReferences);
   FastUtf8::Uniseries sTitle(puzTitle);
   FastUtf8::Uniseries sAuthor;
   uint8_t *puzAuthorFirst;
   uint8_t *puzAuthorLast = nullptr;
 
   // Prepare a wildcarded search string to match a line, within a list of 
   // MLA-style references, where the title matches "clock without hands", 
   // with wildcards in place of the author's last name and first name.
   FastUtf8::Uniseries sSearchPattern("\n*, *.  ");
   sSearchPattern += puzTitle;
 
   // Prepare a set of tokens for slicing the author's name from the rest 
   // of the line.   There is only one token in this set.
   FastUtf8::Uniseries sTokenSet(".");
 
   // Get pointers to the first and last code points within the first title 
   // that matches the search pattern.
   puzAuthorFirst = sReferences.casepFindWild(sSearchPattern);
 
   if (puzAuthorFirst)
   {
      puzAuthorLast = sReferences.pFindToken(puzAuthorFirst, sTokenSet);
   }
 
   // Construct a Uniseries from the content between the pointers.
   if (puzAuthorLast && puzAuthorLast > puzAuthorFirst)
   {
      sAuthor.fromSlice(puzAuthorFirst, puzAuthorLast);
   }
   else
   {
      sAuthor = "No match found for ";
	  sAuthor += puzTitle;
   }
 
   return sAuthor;
}
```
Referring now to our XML example, here’s code from a JSON and XML demo that loads a data file comprising author names and their birth dates and birth places, organized in hierarchies by generation. This code prepares a state identifier, such as “nj”, and puts together a wild select query to populate a result set comprising the names of silent generation authors born in that state.

*Listing Two*

```
// This demo loads a sample file comprising US surnames, birth dates, and 
// birth places (US states), organized by generation, in XML format.   Within 
// entries corresponding to the silent generation, it selects all case-
// insensitive matches on a specific state (New Jersey) and outputs the 
// corresponding surnames and birth dates.
//
void XMLDemoAscii(void)
{
   FastUtf8::Uniseries sSurname;         // Name to be extracted from XML.
   uint8_t *puzSurname, *puzSurnameEnd;  // Content range comprising the name.
   FastUtf8::Uniseries sDOB;             // Date of birth to be extracted.
   uint8_t *puzDOB, *puzDOBEnd;          // Range comprising the date of birth.
   uint8_t *puzMatch;                    // First match on the overall pattern.
   uint8_t *pBuffer;                     // Block containing data from file.
 
   // Load a sample XML file that contains mixed-case ASCII text.
   pBuffer = LoadContent("TwentiethCenturyUS.xml");
 
   if (!pBuffer)
   {
      std::cout << "Could not load TwentiethCenturyUS.xml" << std::endl;
      return;
   }
 
   // When the buffer is wrapped in a Uniseries object, it gets deallocated 
   // when the object is destroyed, unless bDeallocOnDestruct is false.
   FastUtf8::Uniseries sXML = FastUtf8::Uniseries(pBuffer, 
                  /* bWrapBuffer = */ true, /* bDeallocOnDestruct = */ false);
 
   // Prepare a lowercased state identifier for New Jersey.
   uint8_t puzState[3] = "nj";
 
   // Begin the selective targeted wildcard search at the top of the content.
   uint8_t *pTopOfXML = sXML.getLength() ?  sXML.getContent() : nullptr;
 
   if (!pTopOfXML)
   {
      std::cout << "No content found in TwentiethCenturyUS.xml" << std::endl;
      delete[] pBuffer;
      return;
   }
 
   // Prepare a wildcarded search pattern to find silent generation authors 
   // whose birth state, as provided within the XML dataset, can be filled in.
   FastUtf8::Uniseries sBeginPattern(
    "
```
**** ** *");
   FastUtf8::Uniseries sEndPattern(
    " * * * ");
 
   // Set the nesting level at which to seek matches within the loaded XML 
   // content.   Because the zeroth nesting level is outside of any tags 
   // designated in the search pattern, iLevel corresponds to a count of '*' 
   // wildcards, starting with one, between each end of the overall pattern 
   // and the central portion to match to the array entries to be populated.   
   // The first (number 1) '*' wildcard is between "" and 
   // "".
   const int iLevel = 3;
 
   // The count of '*' wildcards restarts within the central portion of the 
   // search pattern.   There, the zeroth '*' wildcard gets matched to the 
   // zeroth array element.   We choose ordinals for matches on the 3rd and 5th 
   // '*' wildcards (zero-based) within the overall pattern.
   const int iSurnameMatch = 3 - iLevel;  // Choose the '*' within surname tags
   const int iDOBMatch = 5 - iLevel;      // Choose the '*' within dob tags
 
   // Prepare an empty result set, to be ordered by surname.
   const std::size_t iOrderBy = static_cast (iSurnameMatch);
   FastUtf8::MatchComparator fComparator(iOrderBy);
   FastUtf8::ResultSet fResultSet(fComparator);
 
   // Set up the search pattern so the authors' birth state matches "nj".
   FastUtf8::Uniseries sPattern = sBeginPattern;
   sPattern += puzState;
   sPattern += sEndPattern;
 
   // Retrieve matches on the '*' wildcards in the search pattern.
   puzMatch = sXML.casepSelectWild(&fResultSet, sPattern, iLevel, pTopOfXML);
 
   if (!puzMatch)
   {
      std::cout << "No match found for pattern containing state " << puzState;
      std::cout << " in TwentiethCenturyUS.xml" << std::endl;
      delete[] pBuffer;
      return;
   }
 
   std::cout << "Searched TwentiethCenturyUS.xml for state " << puzState;
 
   for (const FastUtf8::MatchVector& fVector : fResultSet)
   {
      puzSurname = fVector.matches[iSurnameMatch].pBegin;
      puzSurnameEnd = fVector.matches[iSurnameMatch].pEnd;
      puzDOB = fVector.matches[iDOBMatch].pBegin;
      puzDOBEnd = fVector.matches[iDOBMatch].pEnd;
 
      // Construct a Uniseries from the content between the pointers.
      if (puzSurname)
      {
         sSurname.fromSlice(puzSurname, puzSurnameEnd);
 
         if (puzDOB)
         {
            sDOB.fromSlice(puzDOB, puzDOBEnd);
         }
      }
      else
      {
         sSurname = "No match found for ";
         sSurname += puzState;
         break;
      }
 
      std::cout << std::endl << "   Finding: " << sSurname;
 
      if (sDOB.getLength())
      {
         std::cout << " \t  DOB:" << sDOB;
      }
 
      std::cout << std::endl;
   }
 
   std::cout << std::endl;
   delete[] pBuffer;
   return;
}
   
The demo goes on to show that the same C++ code can be used, with appropriately modified query text, for mixed-case XML data in Russian. What’s more, the demo also shows that the same C++ code can be used if the XML data is converted to JSON format. Only the query and the nesting level need to change, to retarget the code from one format to another.

These demo programs run with very promising performance – but they involve smallish data sets.  Can we put together a combination of methods that will help that performance *remain* usable as the data scales?  That’s where the construction of the Uniseries objects associated with these methods becomes significant.

Machine-generated datasets can grow in a hurry. We need ways to work with them that allow for minimal in-memory data copying. Typical classes used for text handling are intended for smallish use cases: they may allocate memory for a string, copy data into it for use with available methods, and deallocate the memory once the desired processing has been accomplished. That’s too much overhead for use with a large XML or JSON file. Parameterized constructors for the Uniseries C++ class provide an option for working with data already in memory. This leaves the memory management tasks up to code that may, for example, fetch a portion of a large data file into memory via a mapped view.

**Building blocks for queries at virtual address space scale**

The wild select and vectorized wildcard search methods, along with implementations of the targeted wildcard search and the basic content search methods, are invoked with parameters and return values usable to narrow a search, bringing focus onto one or more leave-in-place slices of a prospectively big data set. Any of these methods, or any code that works with a combination of them, can take aim at a slice within a slice. Because the methods target raw text, a data architecture with a focus can apply itself for usability at scale.

There’s much that can be said in favor of limiting the scope of a search for a needle in a haystack. If software can keep track of an address range in which data of interest can be found, it can save the unnecessary overhead of searching outside of that range. For C++ developers, keeping track of an address range typically involves keeping track of pointers. Tracking multiple ranges, each associated with a certain identifiable bunch of data, also involves a degree of data organization that allows for a workable scheme for tracking the ranges.

The world of semistructured data can be thought of as a world effectively working with range tracking schemes, already, because the data is often arranged hierarchically. Within the hierarchy, specific beginning and ending locations for a range are easy for a machine to pick out. At the same time, nothing generates semistructured data faster than a machine. The data may accumulate from sensors, cloud applications, smart appliances, logs, message queues, or other services.

Of course, not all semistructured data is hierarchical. There are various paths toward organizing various forms of data. Most any path might begin with slicing large data chunks down to quickly queryable size. Data can be sliced in many ways – such as by source, by time frame, by purpose, or by its relationship – hierarchically speaking, or otherwise – with other data.

The functionality traditionally used for text isn’t aimed toward sliced data. Classic string functions tend to operate on a string as a whole, ending either at a terminating null or at a limit associated with the string’s full length. Terminating nulls or whole-string lengths aren’t suitable boundaries for functionality that targets in-memory slices of large files. More significantly, object-oriented code applied to strings may treat a text buffer as a fundamental part of an object – a chunk of built-in instance data – and thus a block to be deallocated within the object-oriented paradigm itself. Constructing a slice as a separate object, with a destructor that attempts to deallocate the slice once the object goes out of scope, could have unintended and possibly disastrous results.

What’s needed, and now available with the Uniseries C++ class, is a more scalable way for handling slices of text content. Instances of the class may be arranged, at construction time, to deallocate the text buffer once destruction time comes around. Alternatively, they may be arranged to leave the deallocation task to code external to the class. This alternative is called for when the slice is a portion of a large file that may not be entirely memory-resident.

A virtual memory region can be mapped, just in part, to a file that resides largely on disk. A mapped view gives your code a handy way to address a file as a whole. To map a view of large file and then work with just a slice of it, your code can provide hints to the system, indicating which portions of the file can remain on disk. From there, your code will need a way to find relevant content within the slice. That’s where Uniseries methods such as ::casepFindSlice() can come in handy.

Suppose, for example, that the XML content in the ASCII data file for the JSON and XML demo (of the XML example above) had been a portion of a much larger file. The virtual memory region corresponding to a mapped view for that portion might look something like the green swath in the figure below. If we want to find some particular content within that swath, we first would like to construct a Uniseries object that refers to a portion of it.

We can call a basic search method to locate the beginning of the portion of the hierarchy to pass into the wild select method. But what about the mechanics of managing a large data file? There can be paging overhead getting a usable portion of the content into a virtual memory region and/or locating a particular tag or other landmark within the content. There can be a need for handling either multithreaded acess to the file or updates made to the file by other processes, or both. There also can be platform-specific considerations.

Then again, plenty of documentation covers safe file handling and virtual memory practices. The discussion here has taken over where that documentation tends to leave off, covering methods for working with slices within the larger content. A solution involving semistructured data in quantity is best built with a complete picture in mind.

**Extending the concept**

The use of declarative queries as part of semistructured data handling is a sort of open field. Many possibilities can come to mind besides tokenset search, targeted / vectorized wildcard search, and wild select. The code simplicity and performance benefits of these search techniques, combined with their ease of applicability across natural languages, may well lead to further developments in the realm of declarative functionality. Here are some prospects:

- Queries that provide JOIN functionality incorporating more than a single path within a JSON or XML hierarchy;
- Range-based queries;
- Incorporation in a Node.js addon;
- Integration with a hierarchical path expression engine, regular expression engine, or DMBS;
- Deepened cross-platform support for mapped views;
- Extended internationalization functionality, such as declarative queries that perform UTF-8 normalization;
- Implementations for Swift, Go, Python, or other programming languages;
- A translation layer that interprets basic SQL SELECT statements, converts them into vectorized wildcard search or wild select queries, and appropriately passes back results; or
- Wildcard-driven queries for semistructured data formed as a graph or other schematic arrangement.

There are many more possibilities. But we’ve also come a long way. Some regular expression engines include a recursive feature that can operate somewhat like a wild select query. The syntax of such a regular expression challenges the limits of human comprehensibility, it lacks the equivalent of an ORDER BY clause, and it doesn’t match the performance of a wild select query. But the fact that we have multiple all-in-one-call methods for selecting a dataset from entries within hierarchical content shows ongoing improvement in semistructured data management.

The FastUtf8 source code is available at GitHub > kirkjkrauss > FastUtf8. The above source code listings are extracted from the Demos path within that repository, as is code used to derive performance results described above. Those source code files include SemistructuredSearchDemo.cpp, JsonAndXmlDemo.cpp, and WildSelectvPcre2Perf.cpp, all in the Demos path. Complete code for functional testing appears in the testutf8.cpp file, also in that repository.

WRITTEN BY

Kirk has over a decade’s experience as the lead developer of the runtime components of the PurifyPlus for Windows family of dynamic analysis tools for native code.  He also has experience developing cross-platform multithreaded and distributed computing solutions, native code components, entity analytics and motion processing software, and a range of automated systems.  He has been a contributing author for *Dr.  Dobb’s Journal* and has acted as an expert in matters involving patented inventions.  He is currently developing a scalable DBMS for relational and document-oriented data.

What can you do to help innovators reach their fellow developers? If you’ve got a social network presence that outshines mine, which isn’t a tall order, you might launch a discussion, for starters. Interesting topics for that discussion might include how to get unbiased journalists back into the practice of publishing innovations that matter to developers, how to collect the modest funds needed to create a website that accepts new methods as answers for developer-posed questions, or a newsletter for novel methods implemented as programmatic code that’s thoroughly tested, documented, and demo’d.

The FastUtf8 source code is available at GitHub > kirkjkrauss > FastUtf8. The above source code listings are extracted from that code, including code from files in the Demos path. The listings are formatted using the SyntaxHighlighter library, copyright (c) 2004-2013, Alex Gorbatchev.

*All other materials copyright © 2026 developforperformance.com.*

C++ and its logo are trademarks of the Standard C++ Foundation.   GitHub is a trademark of GitHub, Inc.
