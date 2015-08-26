1. Clone the Git repository.
2. Make sure you have Visual Studio or Xamarin or something similar installed. I used Xamarin because I was on a Mac, but for Windows, Visual Studio.
3. Edit the SQLStructures.cs file. 
4. If you are editing column names of an already existing table, find the SQLTable object within the tableColumnDictionary Dictionary object. Edit the ColumnNames array to add your new column. Edit the CreateTableCommand string to add your column as well. Order matters.
5. If you are adding a new table, add to the dictionary. C# is like Java. Everything else should be all set. 
6. Edit the Program.cs file. Change my absolute paths to your paths. Make sure to download your Google Docs spreadsheet as a tsv. The second parameter in the SQLStructures constructor is the name of the table. It has to match the dictionary entries in the SQLStructures.cs file.
7. Run the program.
8. The Console output should be your SQL commands.
