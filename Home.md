## Options

**-g, --generate-key**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Generates a keypair to use for encryption. Strongly suggested to use with the "p"(password) option:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -g`

**-p, --password**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Specifies a password for the private key:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -k -p "passphrase"`

**-k, --key-path**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Specifies the path to save or load the keys from. (Defaults to the current directory).:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -k C:\keys`

**--public-key**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Specifies a filename for the public key. (Defaults to "/public.syncrypt.key").:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -k C:\keys --public-key /my-public-key.key`

**--private-key**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Specifies a filename for the private key. (Defaults to "/private.syncrypt.key").:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -k C:\keys --public-key /my-private-key.key`

**-i, --input**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Used to specify the input directory for files:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -i C:\docs_to_encrypt`

**-o, --output**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Used to specify the output directory for files:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -o C:\docs_encrypted`

**-d, --decrypt**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Decrypt files from input directory to output directory.:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -d -i C:\docs_encrypted -o C:\docs_decrypted`

**--propagate-deletions**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Deletes files deleted from the source directory without confirmation.:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -i C:\docs_to_encrypt -o C:\docs_encrypted -k C:\keys --propagate-deletions`

**--review-deletions**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Review files marked for deletion.:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe --review-deletions`

**--apply-deletions**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Delete files marked for deletions.:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe --apply-deletions`
  
**-D, --daemon**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Runs as daemon, will scan files at the specified interval (see "timer" option).:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -D -i C:\docs_to_encrypt -o C:\docs_encrypted -k C:\keys --propagate-deletions`
  
**-t, --timer**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Specifies the scan interval in seconds when used with the daemon option.:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -D -t 120 -i C:\docs_to_encrypt -o C:\docs_encrypted -k C:\keys --propagate-deletions`
  
**-q, --quiet**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Silence all output to console except errors.:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -i C:\docs_to_encrypt -o C:\docs_encrypted -k C:\keys --propagate-deletions -q`
  
**--very-quiet**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Silence all output to console including errors (Errors are still logged to a file).:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -i C:\docs_to_encrypt -o C:\docs_encrypted -k C:\keys --propagate-deletions --very-quiet`
  

## Logging

Syncrypt will log to the working directory by default to "syncrypt.log" and "syncrypt_error.log".
You can specify the log level in these files with these flags.

**--log-warnings**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Logs warnings and below to files. (Warning and errors):_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -i C:\docs_to_encrypt -o C:\docs_encrypted -k C:\keys --propagate-deletions --log-warnings`

**--log-info**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Logs infos and below to files. (Info, Ok, Warning and errors). Equivalent to "debug".:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe -i C:\docs_to_encrypt -o C:\docs_encrypted -k C:\keys --propagate-deletions --log-info`

**--help**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Shows help.:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe --help`

**--help**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_Shows version.:_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`syncrypt.exe --version`