***

_Reading_                                                                         
_And_                                                                      
_Simple_                                                                      
_Use_                                                                      

**Correct Rasu File**

 // Comment                                                              
 value1: hello!                                                              
 value2: oh!                                                              
                                                               
 // New comment                                                              
 thevalue: waw!                                                              
 listvalue:                                                              
 	- Potatoes                                                              
 	- Tomatoes                                                              
       - Carrots                                                              
 	- Bread                                                        

**GetList**

        public static void Example()
        {
            // Get list
            List<String> list = WolfLib.Rasu.GetList(@"C:\Users\Loan\Documents\file.txt", "list");
            foreach (String text in list)
            {
                MessageBox.Show(text);
            }
        }

**Get / Set / Delete / Check**

        public static void Example()
        {
            // Get
            MessageBox.Show(WolfLib.Rasu.Get(@"C:\Users\Loan\Documents\file.txt", "value1"));

            // Set
            WolfLib.Rasu.Set(@"C:\Users\Loan\Documents\file.txt", "value1", "newvalue1");

            // Delete
            WolfLib.Rasu.Delete(@"C:\Users\Loan\Documents\file.txt", "value1");

            // Check
            if (WolfLib.Rasu.Check(@"C:\Users\Loan\Documents\file.txt", "value1"))
            {
                MessageBox.Show("value1 exist");
            }
            else
            {
                MessageBox.Show("value1 don't exist");
            }
        }

**MergeFile**

        public static void Example()
        {
            // Merge file
            // Juste copy all values of oldfile in new file (Keep new file format)
            WolfLib.Rasu.MergeFile(@"C:\Users\Loan\Documents\oldfile.txt", @"C:\Users\Loan\Documents\newfile.txt");
        }

***
