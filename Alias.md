# Alias
In Linux, an alias is a shortcut that references a command. An alias replaces a string that invokes a command in the Linux shell with another user-defined string. Aliases are mostly used to replace long commands, improving efficiency and avoiding potential spelling errors. There are two types of aliases to create in Linux: Temporary and Permanent. Temporary aliases can be added using the alias command while permanent aliases require editing system files. In this repository have some file to config alias:
- [Short](#short)
- [Git](#git)
- [C Language](#c-language)
- [Laravel](#laravel)
- [Secret](#secret)

## Short
- md `dir_name` = "mkdir `dir_name` && cd `dir_name`"
- mvl `dir_name` `dir_destination` = "mv `dir_name` `dir_destination` && ls -l"
- cls = "clear && ls -l"

## Git
- gitm `branch_master` `branch_dev` `remote` = "git switch `branch_master` && git merge `branch_dev` && git push `remote` `branch_master` && git switch `branch_dev`"
- gits = "git status"
- gitc = "git commit -m"
- gitl = "git log --oneline"

## C Language
- cmpl = "gcc src/*.c -o bin/main && ./bin/main"

## Laravel
- lm-con = "php artisan make:controller"
- lm-mig = "php artisan make:migration"
- lm-mod = "php artisan make:model"
- migrate = "php artisan migrate"
- serve = "php artisan serve"
- tinker = "php artisan tinker"

## Secret
- custom with your self