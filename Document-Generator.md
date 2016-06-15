# Document Generator
## Util classes to generate documents

### Classes
* `DocumentGenerator` is the root class
* `ConventionGenerator` and others will extend `DocumentGenerator`

## Using
### DocumentGenerator
* Constructor : Takes the concerned user as a parameter. The document will use informations of this user
* Methods :
  * `generate` : Takes the source file to generate (HTML template)
  * `with_context` : Takes a dictionary as context for the document.
  * `save` : Save the file on disk after rendering (not done if save() is not called)
  * `as_html` : To generate the HTML version of the document (updated with context)
  * `as_pdf` : Generate the PDF version and returns the absolute path to the file

## Notes
### Chainable methods :
* `generate`
* `with_context`
* `save`

### Other :
* The context is always charged with the associated profile of the user passed as the constructor's parameter
