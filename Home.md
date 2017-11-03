# Welcome to the iadvize-test wiki!

# technical choices

## API programming language
I used Scala because it is used at iAdvize
## Parser programming language
I used python because it is a simple scripting language, has wrappers with databases and plenty of useful packets.
## Database
I planned on using Sqlite because of the size of the project. It turns out the support of Sqlite types (especially date/time) is chaotic. I resorted to using PostGreSQL, a common production database. I did not use MongoDB because nowadays, it is not a viable option anymore (less efficient than PGSQL to treat JSON)

