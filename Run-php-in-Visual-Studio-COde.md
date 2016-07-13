
### Run files.php in Visual Studio Code

Configurar el task runer 

Aplastar **Ctr+ Shift + P**  y digitar **Configure task Runner** Seguido de esto eligir others y modificar del siguiente modo la sección args.

En esta sección se indico que corra localmente en el puerto **8081**.

    {
        // See https://go.microsoft.com/fwlink/?LinkId=733558
        // for the documentation about the tasks.json format
        "version": "0.1.0",
        "command": "php",
        "isShellCommand": true,
        "args": [
        "-S", "127.0.0.1:8081",
        "-t", "${workspaceRoot}"],
        
        "showOutput": "always"
    }

Aplastar **Ctr+ Shift + P**  y digitar **run build task**
dar un enter y seguido de esto dirigirse a **127.0.0.1:8081**