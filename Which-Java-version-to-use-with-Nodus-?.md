The code of Nodus 7.0 is still Java 7 compatible. However, some of the latest versions of the external libs Nodus rely on need Java 8. It is for instance the case of HSQLDB, one of the DBMS's provided. Therefore, if Nodus needs to run on a computer with Java 7, it can be necessary to downgrade HSQLDB.

Nodus also runs with Java 9. The latest introduces some important changes (limits to reflection, internal API's,...). The code has been adapted, including all what is related to the Mac OS user experience. Unfortunately, the (native) Groovy console is not yet compatible with Java 9 on Mac OS. Therefore, Nodus doesn't use the native Groovy console when running on Java 9 / Mac OS but the simple Nodus console.

Java 9 also introduces a new Doclet and Taglet API for javadoc. The generation of the Nodus javadoc API with Java 9 throws some non blocking warnings and errors. 

The best choice is thus to use Java 8.
  