
***

# Use of the functions of the class FILES                                                     

## getAtLine(path, line)                                                     

Function which returns a value string                                                      
Exemple:                                                     
`String textAtLine = WolfLib.Files.getAtLine("C:\\Users\\LOAN\\Desktop\\WolfLib.txt", 0)`                                                     
textAtLine = "Hello !"                                                     

## writeAtLine(path, text, line)

Function which writes in a text file                                                      
Exemple:                                                     
`WolfLib.Files.writeAtLine("C:\\Users\\LOAN\\Desktop\\MyFile.txt", "Here the text!", 0)`                                                     
Line 1 of MyFile.txt = "Here the text!"      

## encryptFile(inputFile, outputFile, key)

Function that encrypt a file of any extension                                                    
Exemple:                                                     
`WolfLib.Files.encryptFile("C:\\Users\\LOAN\\Desktop\\MyFile.exe", "C:\\Users\\LOAN\\Desktop\\MyFile ENCRYPTED.exe", "12345678")`                                                     
MyFile ENCRYPTED.exe no longer readable

## decryptFile(inputFile, outputFile, key)

Function that decrypt a file of any extension                                                    
Exemple:                                                     
`WolfLib.Files.decryptFile("C:\\Users\\LOAN\\Desktop\\MyFile ENCRYPTED.exe", "C:\\Users\\LOAN\\Desktop\\MyFile DECRYPTED.exe", "12345678")`                                                     
MyFile DECRYPTED.exe is now readable

## encryptFolder(inputFolder, outputFolder, key)

Function that encrypt a folder (encryptFile all files)                                                    
Exemple:                                                     
`WolfLib.Files.encryptFile("C:\\Users\\LOAN\\Files", "C:\\Users\\LOAN\\Files-Encrypted", "12345678")`                                                     
All files are no longer readable

## decryptFolder(inputFile, outputFile, key)

Function that decrypt a folder (decryptFile all files)                                                 
Exemple:                                                     
`WolfLib.Files.decryptFile("C:\\Users\\LOAN\\Files-Encrypted", "C:\\Users\\LOAN\\Files-Decrypted", "12345678")`                                                     
All files are now readable

***