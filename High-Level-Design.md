## Class overview
* FileDialogs.cs - OpenFileDialog provider - used for input file selection
* ReaderCSV.cs - Read input csv using stream reader and provide file contents.
* LogiNextParser.cs - Main parsing logic - parsing file contents into transaction records and initializing and creating the LogiNextSummary object.
* LogiNextDriverSummary.cs - Stores all drivers and manages all driver data and transactions.
* LogiNextDriver.cs - Manages individual driver information and transactions. 
* LogiNextTransaction.cs - Individual transaction logic. Creates transaction record based on one csv line. Implements column sequence specification.
