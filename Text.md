
***

**EncryptToMD5 / EncryptToB64 / EncryptToBinary**

        public static void Example()
        {
            // Encrypt to MD5
            MessageBox.Show(WolfLib.Text.EncryptToMD5("WolfLib, C# library"));

            // Encrypt to B64
            MessageBox.Show(WolfLib.Text.EncryptToB64("WolfLib, C# library", "ToWolfPassword"));

            // Encrypt to Binary
            MessageBox.Show(WolfLib.Text.EncryptToBinary("WolfLib, C# library"));
        }

**DecryptFromMD5 / DecryptFromB64 / DecryptFromBinary**

        public static void Example()
        {
            // Decrypt from MD5 is impossible

            // Decrypt from B64
            MessageBox.Show(WolfLib.Text.DecryptFromB64("V7?!:enb", "ToWolfPassword"));

            // Decrypt from Binary
            MessageBox.Show(WolfLib.Text.DecryptFromBinary("01010111011011110110110001100110010011000110100101100010001011000010000001000011001000110010000001101100011010010110001001110010011000010111001001111001"));
        }

**GetRandomString**

        public static void Example()
        {
            // Get random string
            MessageBox.Show(WolfLib.Text.GetRandomString(16)); // Return a random string with 16 of length
        }

***