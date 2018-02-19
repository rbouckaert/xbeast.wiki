There is a perl script [<code>2xbeast.pl</code>](https://github.com/rbouckaert/xbeast/blob/master/script/2xbeast.pl) that converts a source directory with BEAST 2 code into code that is (mostly) compatible with X-BEAST. To run, go to the source directory that needs converting, and run 

<code>perl /path/to/xbeast/script/2xbeast.pl</code>

to convert all source file as well as the files in sub-directories.

Some changes that the script takes care of are:
* <code>AddOnManager</code> => <code>PackageManager</code>
* <code>AppStore</code> => <code>AppLauncher</code>
* <code>getCitations()</code> => <code>getCitationString()</code>
* <code>getDescription()</code> => <code>getDescriptionString()</code>
* <code>getID()</code> => <code>getId()</code>
* <code>setID()</code> => <code>setId()</code>
* some imports starting with <code>beast</code> now should be <code>xbeast</code>
