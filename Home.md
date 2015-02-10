Welcome to the semtext-nltext wiki!

Currently, we support the following conversions:

  * NLText to SemText 
  * SemText to SemanticString  
  * SemanticString to SemText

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