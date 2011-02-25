# CubicVR.util

util object provides extra utilities for common tasks.  

## Methods:
<br>


### _getScriptContents( id )_  
**Purpose**:  
Get the contents of a DOM script node with id=*id*, or *id*=relative/absolute URL.  
**Parameters**:  
*id* - id of SCRIPT tag or URL  
**Returns**:  
contents of script if successful, empty string if not.  
<br><br>


### _getURL( srcUrl )_  
**Purpose**:  
Get the contents of the document at absolute/relative url *srcUrl*.  
**Parameters**:  
*srcUrl* - URL of document to retrieve.  
**Returns**:  
srcUrl's contents if successful, null if not.  
<br><br>


### _getXML( srcUrl )_  
**Purpose**:  
Get the contents of the document at absolute/relative url *srcUrl*, force XML type.  
**Parameters**:  
*srcUrl* - URL of XML document to retrieve.  
**Returns**:  
srcUrl's contents as XML if successful, null if not.  
<br><br>


### _repackArray( data, stride, count )_  
**Purpose**:  
Given array *data* repack it into an Array of Arrays of size *stride* -- supply count for validation.  
**Parameters**:  
*data* - Source, unpacked array.  
*stride* - Number of elements to pack into each new element.  
*count* (optional) - Total count of repacked element bundles for validation.  
**Returns**:  
repacked Array.  
<br><br>


### _collectTextNode( tn )_  
**Purpose**:  
Collect all the text under the given DOM node *tn*.  Will re-assemble broken text elements automatically.  
**Parameters**:  
*tn* - A DOM node with child elements of text.  
**Returns**:  
All text under DOM node *tn*.  
<br><br>


### _floatDelimArray( float_str, delim )_  
**Purpose**:  
Parse a string *float_str* into an array of floats, use *delim* as a separator.  (similar to common 'explode' or 'split')  
**Parameters**:  
*float_str* - String containing delimited floats, e.g. ` "1.0,2.0,3.0" `  
*delim* - String containing the delimiter, e.g. ` "," `  
**Returns**:  
Array of floats extracted from *float_str* delimited by *delim*.  
<br><br>


### _intDelimArray( int_str, delim )_  
**Purpose**:  
Parse a string *int_str* into an array of integers, use *delim* as a separator.  (similar to common 'explode' or 'split')  
**Parameters**:  
*int_str* - String containing delimited ints, e.g. ` "1,2,3" `  
*delim* - String containing the delimiter, e.g. ` "," `  
**Returns**:  
Array of ints extracted from *int_str* delimited by *delim*.  
<br><br>


### _textDelimArray( text_str, delim )_  
**Purpose**:  
Parse a string *text_str* into an array of strings, use *delim* as a separator.  (similar to common 'explode' or 'split')  
**Parameters**:  
*text_str* - String containing delimited strings, e.g. ` "A,B,C" `  
*delim* - String containing the delimiter, e.g. ` "," `  
**Returns**:  
Array of strings extracted from *text_str* delimited by *delim*.  
<br><br>

