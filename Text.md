
***

# Use of the functions of the class TEXT                                                     

## encryptToMD5(text)                                                     

Function which returns a value string                                                      
Exemple:                                                     
`String encryptedText = WolfLib.Text.encryptToMD5("Hello !")`                                                     
encryptedText = "AA832EEA8427BBCD93A90F2D3BAA3913"                                                     

## encryptToB64(text, key)

Function which returns a value string                                                      
Exemple:                                                     
`String encryptedText = WolfLib.Text.encryptToB64("Hello !", "12345678")`                                                     
encryptedText = "PPaXTvJytOE="      

## decryptFromB64(text, key)

Function which returns a value string                                                      
Exemple:                                                     
`String decryptedText = WolfLib.Text.decryptFromB64("PPaXTvJytOE=", "12345678")`                                                     
decryptedText = "Hello !"    

***