***

_Reading_                                                                         
_And_                                                                      
_Simple_                                                                      
_Use_                                                                      

**Correct Rasu File**

`// Example of a correct rasu file`                                                                         
`// Rasu file comments always starts with double "/"`                                                                
                                                                 
`myRASUvalue: My value into the RASU value`                                                                
`Hello: Hey ! How are you ?!`                                                                
                                                                 
`// RASUVALUE: Value (this is a comment)    `                                                                                    
                                                                
## Instantiate the RASU object

#### To use RASU you need to instantiate it.

        private void Example()
        {

            Rasu MyRasuFile = new Rasu("File path here (or text)");

            // To retrieve RASU information, the file (or text) 
            // must follow the "code" of RASU construction (see above)

        }

#### After that, you can do cool stuff !

### GetFilePath() | GetFileContent() 
        private void Example()
        {

            Rasu MyRasuFile = new Rasu(@"C:\Users\Loan\Dev\RasuFile.txt");

            // This return the RASU file path. (Only work if it's a file)
            MessageBox.Show(MyRasuFile.GetFilePath());
            // This return the RASU file content (or the text)
            MessageBox.Show(MyRasuFile.GetFileContent());

        }

### ReloadFile() | SaveFile()

/!\                               INFORMATIONS                                        /!\

When you are going to change information of your file (or text), you will not modify it directly (for optimization). For your changes to take effect, you must do the SaveFile () function; !

When you want to retrieve information from your file, the information loaded will be the one when the RASU variable is intantiated, to reload the information it is necessary to do the ReloadFile () function; If the information comes from a text, you will need to instantiate the object

/!\                               INFORMATIONS                                        /!\

        private void Example()
        {

            Rasu MyRasuFile = new Rasu(@"C:\Users\Loan\Dev\RasuFile.txt");

            // This reload the file informations
            MyRasuFile.ReloadFile();

            // This save the file informations
            MyRasuFile.SaveFile();

        }

### Get | Set | Delete | Check

For these functions to take effect in the file, you will need to use the SaveFile () method; (except for the Check function)

        private void Example()
        {

            Rasu MyRasuFile = new Rasu(@"C:\Users\Loan\Dev\RasuFile.txt");

            // This replace a value of a RASU value
            MyRasuFile.Set("MyRasuValue", "ValueReplacement yes. :')");

            // This get a value of a RASU value (Here, he return "ValueReplacement yes. :')")
            MessageBox.Show(MyRasuFile.Get("MyRasuValue"));

            // This delete a RASU value
            MyRasuFile.Delete("MyRasuValue");
            
            // This check if a RASU value exist (Here, he return FALSE)
            MessageBox.Show(MyRasuFile.Check("MyRasuValue").ToString());

        }

### MergeFile()

The MergeFile () function will simply copy all the values from the file (or text) from which the function was launched to another RASU file (or text). Unless the value of file 1 does not exist in file 2. This function does not affect comments or spaces.

        private void Example()
        {

            Rasu MyRasuFile = new Rasu(@"C:\Users\Loan\Dev\RasuFile.txt");
            Rasu MySecondRasuFile = new Rasu(@"C:\Users\Loan\Dev\SecondRasuFile.txt");

            MyRasuFile.MergeFile(MySecondRasuFile);

            // Apply changes
            MySecondRasuFile.SaveFile();

        }

***
