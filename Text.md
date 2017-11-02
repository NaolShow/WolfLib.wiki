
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

## encryptToBinary(text)

Function which returns a value string                                                      
Exemple:                                                     
`String encryptedText = WolfLib.Text.encryptToB64("Hello GitHub !")`                                                     
encryptedText = "0100100001100101011011000110110001101111001000000100011101101001011101000100100001110101011000100010000000100001"      

## decryptFromBinary(text)

Function which returns a value string                                                      
Exemple:                                                     
`String decryptedText = WolfLib.Text.decryptFromB64("0100100001100101011011000110110001101111001000000100011101101001011101000100100001110101011000100010000000100001")`                                                     
decryptedText = "Hello GitHub !"    

## getRandomString(length)

Function which returns a value string                                                      
Exemple:                                                     
`String randomString = WolfLib.Text.getRandomString(16)`                                                     
randomString = "Gy7Qa2bp9QwerGpm"    

***