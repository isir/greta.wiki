## List of contents

- [How to launch](https://github.com/isir/greta/wiki/Python-integration#how-to-launch)
- [How to get standard output](https://github.com/isir/greta/wiki/Python-integration#how-to-get-standard-output)
- [How to terminate python program](https://github.com/isir/greta/wiki/Python-integration#how-to-ensure-termination-of-sub-processsub-thread-written-in-python)

## How to launch

To prevent Python environment contamination, most of Greta modules uses independent conda environment for Python integration. To call programs on the conda environment, we recommend to use Windows BATCH file from the Java platform.

When you call commandline programs (e.g., .py files, .bat files), you can call `ProcessBuilder()` in Java8 as follows:

```
        try{
            proc = new ProcessBuilder("python", "Common\\Data\\TurnManagement\\check_env.py").redirectErrorStream(true).redirectOutput(ProcessBuilder.Redirect.INHERIT).start();
            proc.waitFor();
        } catch (Exception e){
           e.printStackTrace();
        }
```

In this example, `check_env.py` python program is called to check the existence of the conda environment. 

The standard output and error of the program is redirected to the standard output and error of the Java main program (usually, displayed to the netbeans output panel). In this method, you cannot capture the output text of the program to use in the latter part of your program. 

By using `proc.waitFor()`, the main Java process stops until the end of the python program.

## How to get standard output

### At the end of program

```
        try{
            proc = new ProcessBuilder("python", "Common\\Data\\TurnManagement\\check_env.py").redirectErrorStream(true).start();
        } catch (Exception e){
           e.printStackTrace();
        }
        inputStream = proc.getInputStream();
        result = new BufferedReader(
                new InputStreamReader(inputStream, StandardCharsets.UTF_8))
                .lines()
                .collect(Collectors.joining("\n")
                );
        System.out.println(".init_TurnManagement_server(): TurnManagement, python env exist: " + result);
```

In this example, `check_env.py` python program is called to check the existence of the conda environment. 

The standard output of the program is captured as InputStream object, which will be read by `BufferedReader`. 
You can get the output only when the program is finished. 

For more information, please refer `auxiliary/TurnManagement/src/greta/auxiliary/TurnManagement/TurnManagement.java`.

### On the fly

You can also capture the output on the fly. 

```
    try {
        String[] cmd = {
                "cmd.exe","/C","conda","activate","greta_deepgram","&&","python","-u",
            System.getProperty("user.dir")+"\\Common\\Data\\DeepASR\\DeepGram\\DeepGram.py",
        };
        Runtime rt = Runtime.getRuntime();
        System.out.println("command:"+cmd[0]+" "+cmd[1]+" "+cmd[2]);

        Process proc = rt.exec(cmd);

        BufferedReader stdInput = new BufferedReader(new InputStreamReader(proc.getInputStream(), "ISO-8859-1"));
        BufferedReader stdError = new BufferedReader(new InputStreamReader(proc.getErrorStream()));

        // Read the output from the command
        System.out.println("Here is the standard output of the command:\n");
        String s = null;
        String pythonOUt = null;

        while ((pythonOut = stdInput.readLine()) != null) {

            System.out.println(pythonOut);

        }

        // Read any errors from the attempted command
        System.out.println("Here is the standard error of the command (if any):\n");
        while ((s = stdError.readLine()) != null) {
            System.out.println(s);
        }   
    } catch (IOException ex) {
        Logger.getLogger(DeepASRFrame.class.getName()).log(Level.SEVERE, null, ex);
    }

```

In this example, the standard output of `DeepGram.py` is captured as `pythonOUt` on the fly (line by line) within the while loop. 

Different from the previous examples, `Runtime.exec()` is called to create the python process as another way to call program (It should be possible to replace them with `ProcessBuilder()` method). 

For more information, please refer `auxiliary/DeepASR/src/greta/auxiliary/deepasr/DeepGramFrame.java`.

## How to ensure termination of sub-process/sub-thread written in Python

XXX