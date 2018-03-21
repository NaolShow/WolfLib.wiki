
***

**ConvertToEmbed**                                                 

        public static void Example()
        {
            // Convert to embed
            /**
             *  Work with:
             *  - Youtube (Videos and lives)
             *  - Twitch
             *  - Daylimotion
             *  - Vimeo
             *  - DropBox
             **/
            MessageBox.Show(WolfLib.Web.ConvertToEmbed("https://www.youtube.com/watch?v=PWKu41j6Pt0"));
        }

**DownloadString**

        public static void Example()
        {
            // Download string
            MessageBox.Show(WolfLib.Web.DownloadString("https://dl.dropboxusercontent.com/s/c3w0mfd8x0d0coj/Hello.txt?dl=0"));
        }

**SendMail**

        public static void Example()
        {
            // Send mail
            /**
             * SMTP:
             * 
             * Yahoo: mail.yahoo.com
             * Wanadoo: smtp.wanadoo.fr
             * Outlook.com (former Hotmail): smtp.live.com
             * Orange: smtp.orange.fr
             * LaPoste: smtp.laposte.fr
             * Gmail: smtp.gmail.com
             * Free: smtp.free.fr
             * Bouygtel: smtp.bouygtel.fr
             **/
            WolfLib.Web.SendMail("smtp.live.com", 587, "sendermail@outlook.fr", "password", "destinationmail@gmail.com", "Subject", "This is\nThe mail text.");
        }

***