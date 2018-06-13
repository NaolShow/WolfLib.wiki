
***

### GetLine / WriteLine / RemoveLine / InsertLine

        public static void Example()
        {
            // Path variable
            String path = @"C:\Users\Loan\Documents\TextFile.txt";

            // Create file
            File.Create(path).Dispose();

            // Insert line
            for (int count = 1; count == 10; count++)
            {
                WolfLib.Files.InsertLine(path, "My inserted line!", count);
            }

            // Write line
            WolfLib.Files.WriteLine(path, "My writed line!", 4);

            // Get line
            MessageBox.Show(WolfLib.Files.GetLine(path, 4)); // Return: "My writed line!"
            MessageBox.Show(WolfLib.Files.GetLine(path, 7)); // Return: "My inserted line!"

            // Delete line
            WolfLib.Files.DeleteLine(path, 4);
        }


***