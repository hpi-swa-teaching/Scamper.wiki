Insert this script into your Squeak workspace:

```smalltalk
| folder packages preamble |
packages := #('Scamper' 'HTML' 'WebClient').
folder := 'Scamper'.

zip := ZipArchive new.
packages do: [:package | | mczStream workingCopy version |

	mczStream := RWBinaryOrTextStream on: (String new: 10000).
	workingCopy := MCWorkingCopy forPackage: (MCPackage new name: package).
	version := workingCopy newVersion fileOutOn: mczStream.
	(zip addString: mczStream contents as: package, '.mcz') desiredCompressionLevel: 0.
].
zip addTree: Smalltalk imagePath match: [:e | e fullName startsWith:
    Smalltalk imagePath , FileDirectory slash , folder].

preamble := String streamContents: [:stream |  
	packages do: [:package |
	stream nextPutAll: 'self fileInMonticelloZipVersionNamed: '''.
	stream nextPutAll: package.
	stream nextPutAll:  '.mcz''.'.
	stream cr.].
	stream nextPutAll: '(self membersMatching: ''' , folder , FileDirectory slash , '*.*'') do: [ :f | self
    extractMember: f].' ].
zip addString: preamble as: 'install/preamble'.

zip writeToFileNamed: 'Scamper.sar'.
```

Modify `packages` and `sarName` as needed, and run the script. Just `Accept` every single popup and wait for the script to finish.

Copy the Scamper directory of your Resources Folder into the root direcotry of the sar archive (which in fact is just a zip archive, so you can use any zip utility).

Congratulations! You will now find the .sar file in the `Resources` folder of your Squeak image.