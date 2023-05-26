**### # Grep**

* **blastn -query trna.fa -subject pum.fa -outfmt 6 -out 10** — запуск blast, берутся файлы с trna.fa и pum.fa, табличный формат 6, название выходного файла 10 

* **blastn -query trna.fa -subject pum.fa -outfmt 7 -out 11** — запуск blast, берутся файлы с trna.fa и pum.fa, формат 7, название выходного файла 11

* **grep -A 3 "EC042 valin" 3 10** — вывод трех строк после текста "EC042 valin" в файле 10

* **grep ">" trna.fa** — вывод названий колонок в файле trna.fa

* **grep ">" trna.fa > SomeFile.txt** — вывод названий колонок в файле trna.fa и отгрузка их в файл SomeFile.txt

* **grep -A 3 "EC042 Ala" 3 10 >> SomeFile.txt** — дозаписать в файл SomeFile.txt

> На сайте https://notebook.community/ssjunnebo/pathogen-informatics-training/Notebooks/BLAST/run_blast нашла алгоритм перехода с blastn (по умолчанию) на megablast.

* **blastn -task megablast -query trna.fa -subject pum.fa -outfmt 6 -out 20** — запуск blast, берутся файлы с trna.fa и pum.fa, табличный формат 6, название выходного файла 10 

