### LogiNextParser
* Initialzes and returns LogiNextSummary object with all calculations. Initializes CSV Reader and parses file contents line by line. Each line is split into comma separated fields, using Regex expression to properly parse fields which use " as a text delimiter. Each line split into csv file fields (columns) creates LogiNextTransaction object, and is added to the LogiNextSummary object list.

~~~ C#
       public LogiNextDriverSummary ParseLogiNextCSV(string filePath)
        {
            LogiNextDriverSummary lnDriverSummary = new LogiNextDriverSummary();

            Regex csvParserRegex = new Regex(",(?=(?:[^\"]*\"[^\"]*\")*(?![^\"]*\"))");
            
            List<string> fileContents = ReaderCSV.GetFileContents(filePath);

            //TODO - refactor
            List<LogiNextTransaction> tempTransactions = new List<LogiNextTransaction>();
            

            foreach (string csvLine in fileContents)
            {
                string[] csvFields = csvParserRegex.Split(csvLine);
                tempTransactions.Add(new LogiNextTransaction(csvFields));
            }

            foreach (LogiNextTransaction transaction in tempTransactions)
            {
                lnDriverSummary.AddTransaction(transaction);
            }
            
            return lnDriverSummary;
        }
~~~