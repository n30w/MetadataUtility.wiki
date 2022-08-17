The main.py module should be the only module that must be run. It is where all the main utility functions live. There are four functions used:

```export_found_to_file```

```export_timecode_to_file```

```export_printer_to_file```

```export_collected_to_file```

Each of these four functions uses a private function called ```_excel_it```, which outputs an excel file based on data it is given. It takes a string called *path* and a dictionary called *data* as its arguments. *path* is the directory where the excel file will be saved, and *data* are the contents of that excel sheet. This function essentially puts *data* into an excel sheet, all the rows and the columns, and exports it to a .xlsx to the desired *path*.