Welcome to the semtext-nltext wiki!

Currently, we support the following conversions:

  * NLText to SemText 
  * SemText to SemanticString  
  * SemanticString to SemText

#### Maven

TODO Update 

<!-- SemText is available on Maven Central. To use it, put this in the dependencies section of your _pom.xml_: -->

Put this in the dependencies section of your _pom.xml_:

```
<dependency>
  <groupId>eu.trentorise.opendata.semtext</groupId>
  <artifactId>semtext-nltext</artifactId>
  <version>0.27.0-SNAPSHOT</version>            
</dependency>
```

#### NLText Usage Example

```
       NLTextConverter conv = NLTextConverter.of(
               UrlMapper.of("http://mysite.org/entities/", 
                            "http://mysite.org/concepts/")); 
                // when creating semtext, string ids will have these prefixes 
                // followed by the numerical ids of found in NLText
        
       SemText semtext = conv.semText(new NLText("ciao"));
```

####  SemanticString Usage Example
```
       SemanticStringConverter conv = SemanticStringConverter.of(
               UrlMapper.of("http://mysite.org/entities/", 
                            "http://mysite.org/concepts/")); 
                // when creating semtext, string ids will have these prefixes 
                // followed by the numerical ids of found in semantic strings
        
       SemText semtext = conv.semText(new SemanticString("ciao"));
       SemanticString semstring = conv.semanticString(SemText.of("ciao"));
```