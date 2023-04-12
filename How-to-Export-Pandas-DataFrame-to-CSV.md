Welcome to the Python wiki!

## How to Export Pandas DataFrame to CSV
#The easiest way to do this :

df.to_csv('file_name.csv')

#If you want to export without the index, simply add index=False;

df.to_csv('file_name.csv', index=False)

#If you getUnicodeEncodeError , simply add encoding='utf-8' ;

df.to_csv('file_name.csv', encoding='utf-8')
