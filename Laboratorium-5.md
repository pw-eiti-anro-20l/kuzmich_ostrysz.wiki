W katalogu roboczym zostal utworzony nowy pakiet o nazwie inverse_kinematics ktory jest kontynuacja pakietu Interpolation. W pakiecie tym zostalo utworzonych 2 now3 pliki: ikin.py, ikin.launch. Program zaimplementowny w tych plikach ma za zadanie wyznaczenie analitycznej kinematyki odwrotnej dla manipulatora, na którym dotychczas pracowano.

W pliku ikin.py zostal napisany program przeliczajacy zadanie odwrotnej kinematyki dla manipulatora,
program pobiera parametry z pliku mdh_value.json, odczytuje dane z wezla interpolation, nastepnie oblicza zadanie odwrotnej kinematyki i publikuje informacje. 

W pliku ikin.launch zosta napisany program ktorego zadaniem jest uruchomienie wezlow rviz, ikin, oint, robot_state_publisher i wczytanie odpowiednich danych z serwera parametrow. 

Schemat komunikacji miedzy wezlami opisany jest ponizszym grafem:


