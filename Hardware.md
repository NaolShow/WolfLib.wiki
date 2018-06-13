
***

### GetMacAddress / GetProcessorId / GetHDDSerialNumber / GetBoardMaker / GetRAM

        public static void Example()
        {
            // Get mac address
            MessageBox.Show(WolfLib.Hardware.GetMACAddress());

            // Get processor id
            MessageBox.Show(WolfLib.Hardware.GetProcessorId());

            // Get hdd serial number
            MessageBox.Show(WolfLib.Hardware.GetHDDSerialNumber());

            // Get board maker
            MessageBox.Show(WolfLib.Hardware.GetBoardMaker());

            // Get ram
            MessageBox.Show(WolfLib.Hardware.GetRAM().ToString()); // Return double
        }

***
   