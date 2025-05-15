Die Klasse filesanddata dient zur extrahierung von EUC_2D Datensätzen aus .tsp Dateien.

Konstruktor 
* filedir 
ist der Dateipfad der Datei aus der die Daten extrahiert werden
* citys
ist die Liste mit den Tupeln(x_koordinate,y_koordinate)

Funktionen
* extract_citys_as_lists_from_file
nimmt als parameter den Dateipfad auf und gibt die Liste mit de koordinaten Tupeln aus
Ruft die Helfer Funktion create_data_tuple auf  
* create_data_tuple
ist eine Helferfunktion 
Kriegt eine Zeile mit 3 Mehrzahligen Zahlen als String als Parameter
und gibt ein tuple aus den letzen beiden zahlen raus.

![image](https://github.com/user-attachments/assets/f910f1c2-2003-4145-86c8-285ac3a29384)
