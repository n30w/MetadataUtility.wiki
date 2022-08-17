The main.py module should be the only module that must be run. It is where all the main utility functions live. There are four functions used:

```export_found_to_file```
This function has two parameters: *list* and *path*. *list* is the data that you want to be stored to the excel file, and path is the directory of where you want the data to be stored. The main purpose of this function is to encode the *list*, which is a multidimensional list in which each index contains a tuple containing the title of a video its corresponding URL, into a dictionary. This dictionary is then passed to the function, ```_excel_it``` to print out the data to an excel sheet. This function is used throughout the code to export results of the finder module's classes.

```export_timecode_to_file```


```export_printer_to_file```

```export_collected_to_file```

Each of these four functions use a private function called ```_excel_it```, which outputs an excel file based on data it is given. It takes a string called *path* and a dictionary called *data* as its arguments. *path* is the directory where the excel file will be saved, and *data* are the contents of that excel sheet. This function essentially puts *data* into an excel sheet, all the rows and the columns, and exports it to a .xlsx to the desired *path*.