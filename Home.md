# O2 wiki

## Getting started

In order to start to use O2, after installing it on your computer, see the examples in the *Examples* directory:

- ```AddressBook.o2``` shows how to use the *rules* of type *E-mail address*, *Highlight*, *Internet link*, *Recurrence* to organize contact informations and recurrences of your relatives, friends, co-workers. The example also shows how to use the *relations* to connect husbands with wives, brothers with sisters, companies with employees.
- ```PasswordWallet.o2``` shows how to use the *rule* of type *Password* to create a safe place to store the credentials of your accounts. The password to open the file is ```password```.

### Install with Windows Package Manager

```
> winget install --id=maurizuki.O2 -e
```

## Source code

O2 is developed with Embarcadero® Delphi and written mainly in Object Pascal.

To compile the source code, you first need to install the [JEDI Visual Component Library](https://github.com/project-jedi/jvcl).

### Clone with Git

```
> git clone https://github.com/maurizuki/O2.git O2
```