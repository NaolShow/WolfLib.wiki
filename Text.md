
***

# Use of the functions of the class TEXT                                                     

## EncryptToMD5(text)                                                     

Function which returns a value string                                                      
Exemple:                                                     
`String encryptedText = WolfLib.Text.EncryptToMD5("Hello !")`                                                     
encryptedText = "AA832EEA8427BBCD93A90F2D3BAA3913"                                                     

## EncryptToB64(text, key)

Function which returns a value string                                                      
Exemple:                                                     
`String encryptedText = WolfLib.Text.EncryptToB64("Hello !", "12345678")`                                                     
encryptedText = "PPaXTvJytOE="      

## DecryptFromB64(text, key)

Function which returns a value string                                                      
Exemple:                                                     
`String decryptedText = WolfLib.Text.DecryptFromB64("PPaXTvJytOE=", "12345678")`                                                     
decryptedText = "Hello !"    

## EncryptToBinary(text)

Function which returns a value string                                                      
Exemple:                                                     
`String encryptedText = WolfLib.Text.EncryptToBinary("Hello GitHub !")`                                                     
encryptedText = "0100100001100101011011000110110001101111001000000100011101101001011101000100100001110101011000100010000000100001"      

## DecryptFromBinary(text)

Function which returns a value string                                                      
Exemple:                                                     
`String decryptedText = WolfLib.Text.DecryptFromBinary("0100100001100101011011000110110001101111001000000100011101101001011101000100100001110101011000100010000000100001")`                                                     
decryptedText = "Hello GitHub !"    

## GetRandomString(length)

Function which returns a value string                                                      
Exemple:                                                     
`String randomString = WolfLib.Text.GetRandomString(16)`                                                     
randomString = "Gy7Qa2bp9QwerGpm"    

***