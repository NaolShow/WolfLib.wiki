
***

# Use of the functions of the class WEB                                                     

## ConvertToEmbed(url)                                                     

Function which returns a value string                                                      
Exemple:                                                     
`String embedURL = WolfLib.Web.ConvertToEmbed("https://www.youtube.com/watch?v=Q3zifsTPy7A")`                                                     
embedURL = "https://www.youtube.com/embed/Q3zifsTPy7A"                                                     

Work with:                                             
- Youtube (and lives)                                             
- Twitch                                             
- Dailymotion                                             
- Vimeo                                             
- DropBox                                                                                          

## DownloadString(url)

Function which returns a value string                                                      
Exemple:                                                     
`String stringFile = WolfLib.Web.DownloadString("https://dl.dropboxusercontent.com/s/c3w0mfd8x0d0coj/Hello.txt?dl=0")`                                                     
stringFile = "YES !"  

## SendMail(SMTP, portDefault587, senderEmail, senderPassword, destination, subject, mailText)

Function which send a mail                                                      
Exemple:                                                     
`SendMail("smtp.live.com", 587, "senderEmail@outlook.fr", "senderPassword7", "destination@outlook.fr", "Hello!", "Here my text :p")`                                                            

***