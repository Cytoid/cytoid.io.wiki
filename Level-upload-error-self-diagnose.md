## file specified in metadata not found
You referenced a file that doesn't exist in the package.
Example:
```json
{
  "background": {
    "path": "dark_sheep_bg_16_9.png"
  }
}
```
while `dark_sheep_bg_16_9.png` does not exist.

## Zip package invalid
The zip package you uploaded can not be extracted. Make sure you create the zip package with a supported program.

## zip package too large
The error raised when a ZIP file would require ZIP64 functionality but this has not been enabled on the server.

## cant find the specified file in the zip package
A required key in the JSON file was not found.

## Can not parse level.json. Invalid file format.
Your level.json is in a bad format. Remove any comments or weird characters. Make sure it passes [JSONLint](https://jsonlint.com/)

## the package does not exist
This is likely a glitch. Try again and if it still doesn't work, contact the developers.

## at least one chart required!
You need to specify at least one chart in the level.

## Unknown error during music preview generation
This error occurs when we're unable to create a preview for your music. Check that your audio file is valid.


## value id does not match regex '^[a-z0-9_]+([-_.][a-z0-9_]+)+$'
This is essentially saying your level id must be following a specific format: lowercase letters or numbers connected by ".", "-" or "_".

## xxxxxx: required field
xxxxxx is a required field in your `level.json`, but it is missing.
