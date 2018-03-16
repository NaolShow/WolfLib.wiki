
***

# Use of the functions of the class FILES                                                     

## GetLine(path, line)                                                     

Function which returns a value string                                                      
Exemple:                                                     
`String textAtLine = WolfLib.Files.GetLine("C:\\Users\\LOAN\\Desktop\\WolfLib.txt", 0)`                                                     
textAtLine = "Hello !"                                                     

## WriteLine(path, text, line)

Function which writes in a text file                                                      
Exemple:                                                     
`WolfLib.Files.WriteLine("C:\\Users\\LOAN\\Desktop\\MyFile.txt", "Here the text!", 0)`                                                     
Line 1 of MyFile.txt = "Here the text!"      

## RemoveLine(path, line)

Function which remove a line in a text file                                                      
Exemple:                                                     
`WolfLib.Files.RemoveLine("C:\\Users\\LOAN\\Desktop\\MyFile.txt", 0)`                                                     
Line 1 of MyFile.txt = ""  

## InsertLine(path, text, line)

Function which insert text in a text file                                                      
Exemple:                                                     
`WolfLib.Files.InsertLine("C:\\Users\\LOAN\\Desktop\\MyFile.txt", "Here the text!", 0)`                                                     
Line 1 of MyFile.txt = "Here the text!"  

## EncryptFile(inputFile, outputFile, key)

Function that encrypt a file of any extension                                                    
Exemple:                                                     
`WolfLib.Files.EncryptFile("C:\\Users\\LOAN\\Desktop\\MyFile.exe", "C:\\Users\\LOAN\\Desktop\\MyFile ENCRYPTED.exe", "12345678")`                                                     
MyFile ENCRYPTED.exe no longer readable

## DecryptFile(inputFile, outputFile, key)

Function that decrypt a file of any extension                                                    
Exemple:                                                     
`WolfLib.Files.DecryptFile("C:\\Users\\LOAN\\Desktop\\MyFile ENCRYPTED.exe", "C:\\Users\\LOAN\\Desktop\\MyFile DECRYPTED.exe", "12345678")`                                                     
MyFile DECRYPTED.exe is now readable

## EncryptFolder(inputFolder, outputFolder, key)

Function that encrypt a folder (encryptFile all files)                                                    
Exemple:                                                     
`WolfLib.Files.EncryptFolder("C:\\Users\\LOAN\\Files", "C:\\Users\\LOAN\\Files-Encrypted", "12345678")`                                                     
All files are no longer readable

## DecryptFolder(inputFile, outputFile, key)

Function that decrypt a folder (decryptFile all files)                                                 
Exemple:                                                     
`WolfLib.Files.DecryptFolder("C:\\Users\\LOAN\\Files-Encrypted", "C:\\Users\\LOAN\\Files-Decrypted", "12345678")`                                                     
All files are now readable

## GetValue(path, valueName)

Function that get value from the name                                              
Exemple:                                                     
`MessageBox.Show(WolfLib.Files.GetValue("C:\\Users\\LOAN\\MyFile.txt", "my_value"))`                                                                                               
MyFile.txt content:                                          
`my_value: Hello ToWolf!`                                          
Return:                                          
`Hello ToWolf!`                                          

## SetValue(path, valueName, valueReplacement)                                          
                                          
Function that set value from the name                                                                                        
Exemple:                                                                                               
`WolfLib.Files.GetValue("C:\\Users\\LOAN\\MyFile.txt", "my_value", "Hello Loan!"))`                                                                                               
MyFile.txt content:                                          
`my_value: Hello ToWolf!`                                          
MyFile.txt after:                                          
`Hello Loan!`                                          
                                          
***