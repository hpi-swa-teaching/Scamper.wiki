Insert this script into your Squeak workspace:

```smalltalk
|packages sarName preamble|


sarName := 'Scamper-Release-X.X'.
packages := 'HTML HTML-Tests Scamper-Core Scamper-Tests WebClient'.
preamble := String new.
zip := ZipArchive new.
mczStream := RWBinaryOrTextStream on: (String new: 10000).

packages substrings do: [ :package | 
	workingCopy := MCWorkingCopy forPackage: (MCPackage new name: package).
	version := workingCopy newVersion.
	version fileOutOn: mczStream.
	(zip addString: mczStream contents as: package , '.mcz') desiredCompressionLevel: 0.
	preamble := preamble, String cr, 'self fileInMonticelloZipVersionNamed:''' , package , '.mcz''.'.
].

zip addString: preamble as: 'install/preamble'.
zip writeToFileNamed: sarName , '.sar'.
```

Modify `packages` and `sarName` as needed, and run the script. Just `Accept` every single popup and wait for the script to finish.

Congratulations! You will now find the .sar file in the `Resources` folder of your Squeak image.