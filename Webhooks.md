DocTo can call out to a web hook URL with details of each event.

## events

### Converted

Each time a file is converted the url is called with the following parameters.

    action=convert
    type=**Type of conversion as wdFormat value or integer as input**
    inputfilename=**Filename of input file**
    outputfilename=**Filename converted file was written to**

### Error

Each time DocTo fails to convert.

    action=error
    type=**Type of conversion as wdFormat value or integer as input**
    inputfilename=**Filename of input file**
    outputfilename=**Filename converted file was written to**
    error=**Error Text provided**





