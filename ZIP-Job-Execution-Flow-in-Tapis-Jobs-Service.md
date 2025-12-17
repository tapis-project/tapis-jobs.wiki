# ZIP Job Execution Flow in Tapis Jobs Service

## Overview
This document describes how ZIP runtime jobs are executed in the Tapis Jobs service, and specifically how environment variables are passed to the job.

## Architecture

The ZIP job execution involves several key components working together:

### 1. **Job Staging Phase** (ZipStager)
**Location**: [tapis-jobs/tapis-jobslib/src/main/java/edu/utexas/tacc/tapis/jobs/stagers/zip/ZipStager.java](https://github.com/tapis-project/tapis-jobs/blob/local/tapis-jobslib/src/main/java/edu/utexas/tacc/tapis/jobs/stagers/zip/ZipStager.java)

**What it does**:
- Unpacks the ZIP/TAR archive to the execution directory
- Determines the application executable from the manifest
- Creates the wrapper script: `tapisjob.sh`
- Creates the environment variable file: `tapisjob.env`

**Key Methods**:
- `stageJob()` - Main staging orchestration method that calls all staging steps:
  1. Checks that `unzip` command is available
  2. Stages (transfers) the app archive to the remote system
  3. Extracts the ZIP/TAR archive
  4. Determines the app executable path
  5. Creates and installs `tapisjob.sh` wrapper script
  6. Creates and installs `tapisjob.env` environment file

- `generateWrapperScriptContent()` - Generates the bash wrapper script that will execute the actual application

- `generateEnvVarFileContent()` - Delegates to ZipRunCmd to generate environment variable file

### 2. **Command Generation Phase** (ZipRunCmd)
**Location**: [tapis-jobs/tapis-jobslib/src/main/java/edu/utexas/tacc/tapis/jobs/stagers/zip/ZipRunCmd.java](https://github.com/tapis-project/tapis-jobs/blob/local/tapis-jobslib/src/main/java/edu/utexas/tacc/tapis/jobs/stagers/zip/ZipRunCmd.java)

**What it does**:
- Generates the bash command that will be executed by the wrapper script
- Formats environment variables into the `tapisjob.env` file

**Key Methods**:
- `generateExecCmd(Job job)` - Creates the command that launches the application executable
  - For FORK jobs: runs in background with `nohup` and captures the PID
  - For BATCH jobs: runs in foreground for scheduler submission
  - **Crucially**: This command **sources** the environment file using `. ./tapisjob.env`
  
  ```bash
  # Format of generated wrapper script:
  # Export Tapis and user defined environment variables.
  . ./tapisjob.env
  
  # Launch app executable (FORK example with background execution)
  nohup ./tapisjob_app.sh <appArgs> > tapisjob.out 2>&1 &
  pid=$!
  echo $pid > ./tapisjob.pid
  echo $pid
  ```

- `generateEnvVarFileContent()` - Calls `JobUtils.generateEnvVarFileContentForZip()` to format environment variables

### 3. **Environment Variable Generation** (JobUtils)
**Location**: [tapis-jobs/tapis-jobslib/src/main/java/edu/utexas/tacc/tapis/jobs/utils/JobUtils.java](https://github.com/tapis-project/tapis-jobs/blob/local/tapis-jobslib/src/main/java/edu/utexas/tacc/tapis/jobs/utils/JobUtils.java) (lines 302-327)

**What it does**:
Generates the content of the `tapisjob.env` file

```java
public static String generateEnvVarFileContentForZip(List<Pair<String, String>> env)
{
    StringBuilder buf = new StringBuilder(1024);
    
    // Write each assignment to the buffer.
    for (var pair : env) {
        // Always use export <key>= to start.
        buf.append("export ").append(pair.getKey()).append("=");
        // Only append the value if it is set.
        var value = pair.getValue();
        if (value != null && !value.isEmpty()) {
            buf.append(TapisUtils.conditionalQuote(value));
        }
        buf.append("\n");
    }
    
    return buf.toString();
}
```

**Output Format** (example `tapisjob.env`):
```bash
export PATH="/usr/local/bin:/usr/bin"
export HOME="/home/user"
export _tapisJobName="my-job"
export _tapisJobUUID="abc-123-def"
export TAPIS_CUSTOM_VAR="custom_value"
```

### 4. **Job Submission Phase** (ZipLauncher)
**Location**: [tapis-jobs/tapis-jobslib/src/main/java/edu/utexas/tacc/tapis/jobs/launchers/ZipLauncher.java](https://github.com/tapis-project/tapis-jobs/blob/local/tapis-jobslib/src/main/java/edu/utexas/tacc/tapis/jobs/launchers/ZipLauncher.java)

**What it does**:
- Executes the wrapper script on the remote execution system
- Captures the process ID for FORK jobs or batch job ID for BATCH jobs

**Key Methods**:
- `launch()` - Main launch method that:
  1. Gets the launch command from `getLaunchCommand()`
  2. Logs the command
  3. Executes the command via SSH on the remote system
  4. Captures the result and process ID
  5. Saves the remote job ID to the database

- `getLaunchCommand()` - Generates the SSH command to execute the wrapper script
  ```java
  // For FORK jobs (executes in background):
  cd /path/to/exec/dir;./tapisjob.sh
  
  // For BATCH jobs (submitted to scheduler):
  cd /path/to/exec/dir;sbatch tapisjob.sh
  ```

## Environment Variable Passing Mechanism

### The Flow:

1. **Collection**: All environment variables (Tapis-provided and user-defined) are collected and stored as `List<Pair<String, String>>` in the ZipRunCmd object

2. **File Generation**: When `generateEnvVarFileContent()` is called, the list is converted to shell export statements and written to the `tapisjob.env` file

3. **File Installation**: The `tapisjob.env` file is uploaded to the remote execution system's working directory

4. **Execution**: The wrapper script `tapisjob.sh` sources this file at runtime:
   ```bash
   . ./tapisjob.env  # This loads all exported variables into the shell environment
   ```

5. **Inheritance**: When the user's application is spawned from the wrapper script, it inherits all the environment variables from the shell that sourced `tapisjob.env`

### Key Points:

- **Not Command-Line Arguments**: Environment variables are NOT passed as command-line arguments
- **File-Based Approach**: They are written to a file and sourced by the shell script
- **Proper Quoting**: Values are conditionally quoted using `TapisUtils.conditionalQuote()` to handle spaces and special characters
- **Shell Export**: Each variable is prefixed with `export` so it's available to child processes

## Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│ JobQueueProcessor (SUBMITTING_JOB state)                    │
│ → jobCtx.submitJob()                                        │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ JobExecutionContext.submitJob()                             │
│ → JobLauncherFactory.getInstance()                          │
│ → Returns ZipLauncher                                       │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ ZipLauncher.launch()                                        │
│ 1. Gets launch command: cd <exec_dir>;./tapisjob.sh         │
│ 2. Executes via SSH on remote system                        │
│ 3. Captures PID from script output                          │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
    ┌────────────────────────────────────────┐
    │ Remote Execution System                │
    │                                        │
    │ $ cd /scratch/jobs/job-123/exec        │
    │ $ ./tapisjob.sh                        │
    │                                        │
    │ ┌──────────────────────────────────┐   │
    │ │ tapisjob.sh (wrapper script)      │   │
    │ │ ────────────────────────────────  │   │
    │ │ #!/bin/bash                       │   │
    │ │ . ./tapisjob.env ◄─ SOURCES ENV   │   │
    │ │ nohup ./app ... > out 2>&1 &      │   │
    │ │ pid=$!                            │   │
    │ │ echo $pid > ./tapisjob.pid        │   │
    │ │ echo $pid                         │   │
    │ └──────────────────────────────────┘   │
    │           │                            │
    │           ▼                            │
    │ ┌──────────────────────────────────┐   │
    │ │ tapisjob.env (env file)          │   │
    │ │ ────────────────────────────────  │   │
    │ │ export PATH="/usr/bin:..."        │   │
    │ │ export HOME="/home/user"          │   │
    │ │ export _tapisJobUUID="abc-123"    │   │
    │ │ export CUSTOM_VAR="value"         │   │
    │ └──────────────────────────────────┘   │
    │           │                            │
    │           ▼                            │
    │ ┌──────────────────────────────────┐   │
    │ │ ./app (user application)         │   │
    │ │ Receives all env vars from shell │   │
    │ └──────────────────────────────────┘   │
    └────────────────────────────────────────┘
```

## File Structure on Remote System

After staging, the execution directory contains:

```
/scratch/jobs/job-uuid/exec/
├── tapisjob.sh              # Wrapper script (executable)
├── tapisjob.env             # Environment variable definitions
├── tapisjob.pid             # PID file for FORK jobs
├── tapisjob_app.sh          # (Optional) Application wrapper from manifest
├── tapisjob.out             # Standard output
├── tapisjob.err             # Standard error
└── [app files and directories from unpacked ZIP]
    ├── app/
    │   └── main.exe
    └── data/
        └── config.json
```

## Related Constant Definitions

From [JobExecutionUtils.java](tapis-jobs/tapis-jobslib/src/main/java/edu/utexas/tacc/tapis/jobs/worker/execjob/JobExecutionUtils.java):

```java
public static final String JOB_WRAPPER_SCRIPT        = "tapisjob.sh";
public static final String JOB_ENV_FILE              = "tapisjob.env";
public static final String JOB_ZIP_PID_FILE          = "tapisjob.pid";
public static final String ZIP_FILE_EXTENSION        = ".zip";
public static final String UNZIP_COMMAND             = "unzip";
```

## Summary

**Where ZIP jobs execute**: On the remote execution system specified in the system configuration, in the execution directory (typically `/scratch/jobs/<uuid>/exec/` or similar)

**How environment variables are passed**:
1. All environment variables are formatted as shell `export` statements
2. Written to a `tapisjob.env` file in the execution directory
3. The wrapper script (`tapisjob.sh`) sources this file with `. ./tapisjob.env`
4. All spawned processes inherit these variables from the shell environment

**Why this approach**:
- File-based approach avoids shell quoting issues with complex values
- Works consistently across different scheduler backends (FORK, BATCH)
- Allows for large numbers of environment variables
- Compatible with shell script execution model
- Proper separation of concerns (staging, execution, monitoring)
