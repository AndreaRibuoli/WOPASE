# WOPASE

### Without PASE — A Native ILE Package Manager for IBM i

**WOPASE** installs IBM i packages directly from GitHub repositories 
or local Integrated File System (IFS) directories using only native 
ILE CL and system APIs.
No PASE environment, no `curl`, no `bash`, no `git` — just pure ILE.

Curiously, *WOPASE* is also the name of a fine yarn of Italian origin...

WOPASE is the evolution of [PASERIE](https://github.com/AndreaRibuoli/PASERIE), 
redesigned from the ground up to eliminate all dependencies on the PASE environment. 
Where PASERIE relied on PASE tools (`curl`, `bash`, `git`) for downloading and bootstrapping 
and on PASE `libcurl` for executing, WOPASE implements HTTPS communication natively in ILE CL 
using sockets, GSKit TLS, and `iconv` for codepage conversion.

```
      GitHub Repository                       Local IFS Directory
      ┌────────────────┐                      ┌────────────────┐
      │  GUIDANCE.TXT  │                      │  GUIDANCE.TXT  │
      │  QCLSRC/       │                      │  QCLSRC/       │
      │  QCMDSRC/      │                      │  QCMDSRC/      │
      │  ...           │                      │  ...           │
      └───────┬────────┘                      └───────┬────────┘
              │                                       │
       HTTPS / TLS 1.2+                         CPYFRMSTMF
       (GSKit + sockets)                       (IFS -> QSYS)
              │                                       │
              └───────────────────┬───────────────────┘
                                  │
                          ┌───────▼────────┐
                          │                │
                          │   Q T E M P    │
                          │                │
                          └───────┬────────┘
                                  │
                        QTEMP/QCLSRC(BUILD)
                       compiled and executed
                                  │
                          ┌───────▼────────┐
                          │                │
                          │  Target  Lib   │
                          │                │
                          └────────────────┘
```

## Why WOPASE?

PASERIE requires a working PASE environment with open-source packages installed from a 32-bit customized bundle.
WOPASE removes it entirely:

- **Zero external dependencies** — everything runs in ILE, using only APIs shipped with IBM i
- **Direct TLS connection (`INSTALL`)** — connects to `raw.githubusercontent.com` over HTTPS using GSKit
- **Local IFS installation (`INSTALLOC`)** — builds and installs packages directly from a local IFS folder without network access
- **Automatic codepage handling** — converts UTF-8 content to EBCDIC via `iconv` (or `CPYFRMSTMF` for local files)
- **Same GUIDANCE.TXT format** — fully compatible with existing PASERIE-packaged repositories

## Installation

The simplest installation is via PASERIE:

~~~
PASERIE/INSTALL REPO_OWNER(AndreaRibuoli) REPOSITORY(WOPASE)
~~~

Should you prefer, I can provide you a SAVEFILE (see e-mail below).

### TLS Requirements (for `WOPASE/INSTALL`)

To install remote packages over HTTPS, CA certificates enabling SSL sessions 
with `raw.githubusercontent.com` must be present in the IBM i **\*SYSTEM** certificate store. 
When missing, they can be loaded by means of IBM i *Digital Certificate Manager* (**DCM**).

In order for you to run `WOPASE/INSTALL` successfully, also check that you are authorized to the `/QIBM/UserData/ICSS/Cert/Server` path:

![NoAuth](MissingAuth.png)

You will need the following rights:

* **\*RX** on `/QIBM/UserData/ICSS/Cert/Server` and 
* **\*R** on `/QIBM/UserData/ICSS/Cert/Server/DEFAULT.KDB`

To diagnose what is not working as expected you can always use the `VERBOSE(L)` option.
In this case the printout will report:

```
*...+....1....+....2....+....3....+....4....+....5....+....6....+....7....+....8
API gsk_environment_init() failed with GSK_IBMI_ERROR_NO_ACCESS (6003)          
```

## Updates

To perform an update, *WOPASE* can rebuild itself either from the latest GitHub source code or from a local IFS checkout:

```
/* From GitHub */
WOPASE/INSTALL REPO_OWNER(AndreaRibuoli) REPOSITORY(WOPASE) RUNUNDER(*CURRENT)

/* From a local IFS directory */
WOPASE/INSTALLOC LOCAL_PATH('/home/myuser/WOPASE') RUNUNDER(*CURRENT)
```

The first WOPASE installation will build the objects with the \*CURRENT ownership.
To leverage the **new *RUNUNDER* default** (`*WOPASE`) I suggest creating the user profile **WOPASE** (as explained in *The new RUNUNDER option*) and transferring ownership of all objects in the WOPASE library to the WOPASE user.

In this environment the standard update will be executed with:

```
WOPASE/INSTALL REPO_OWNER(AndreaRibuoli) REPOSITORY(WOPASE)
```

## Enabling Auto-Upgrade for WOPASE

For the `WOPASE` library to support self-upgrading, its library objects and resources must be owned by (or explicitly authorized to) the `WOPASE` user profile.

### ⚠️ Important: Do Not Run `PASERIE/INSTALL` via `SBMJOB USER(WOPASE)`

Do **not** submit the installation job under the `WOPASE` profile (`SBMJOB ... USER(WOPASE)`):

* **Why it fails:** The initial installation phase (`PASERIE/INSTALL`) performs network downloads using PASE-enabled tooling. Those PASE and networking resources belong to your administrative/installing profile—not the restricted `WOPASE` service profile. Running `PASERIE/INSTALL` under `WOPASE` will fail because the profile lacks the PASE environment and network privileges required for the initial fetch.

### Recommended Setup Order

1. **Run `PASERIE/INSTALL` under your administrative profile** (the profile with PASE and external network access) so the initial download completes cleanly.
2. **Transfer object ownership to `WOPASE`** once the library is created, so subsequent auto-upgrades running under `WOPASE` can replace objects in place:

```cl
CHGOBJOWN OBJ(WOPASE/GETPAT)    OBJTYPE(*PGM)    NEWOWN(WOPASE) CUROWNAUT(*REVOKE)
CHGOBJOWN OBJ(WOPASE/INSTALL)   OBJTYPE(*PGM)    NEWOWN(WOPASE) CUROWNAUT(*REVOKE)
CHGOBJOWN OBJ(WOPASE/INSTALL_L) OBJTYPE(*PGM)    NEWOWN(WOPASE) CUROWNAUT(*REVOKE)
CHGOBJOWN OBJ(WOPASE/INSTALL_S) OBJTYPE(*PGM)    NEWOWN(WOPASE) CUROWNAUT(*REVOKE)
CHGOBJOWN OBJ(WOPASE/INSTALLOC) OBJTYPE(*PGM)    NEWOWN(WOPASE) CUROWNAUT(*REVOKE)
CHGOBJOWN OBJ(WOPASE/INSTALL)   OBJTYPE(*CMD)    NEWOWN(WOPASE) CUROWNAUT(*REVOKE)
CHGOBJOWN OBJ(WOPASE/INSTALLOC) OBJTYPE(*CMD)    NEWOWN(WOPASE) CUROWNAUT(*REVOKE)
CHGOBJOWN OBJ(WOPASE/INSTALL)   OBJTYPE(*PNLGRP) NEWOWN(WOPASE) CUROWNAUT(*REVOKE)
CHGOBJOWN OBJ(WOPASE/INSTALLOC) OBJTYPE(*PNLGRP) NEWOWN(WOPASE) CUROWNAUT(*REVOKE)
CHGAUT OBJ('/QSYS.LIB/WOPASE.LIB') USER(WOPASE) DTAAUT(*RWX) OBJAUT(*ALL)
```

### Installing from GitHub (`WOPASE/INSTALL`)

```
WOPASE/INSTALL REPO_OWNER(AndreaRibuoli) REPOSITORY(SIMPLE)
```

| Parameter | Description | Default |
|-----------|-------------|---------|
| **REPO_OWNER** | GitHub repository owner | *(required)* |
| **REPOSITORY** | Repository name | *(required)* |
| **YOURGITPAT** | GitHub personal access token | `*NONE` |
| **TGTLIB** | Target library for compiled objects (`*REPOSITORY` uses the repository name) | `*REPOSITORY` |

### Installing from Local IFS (`WOPASE/INSTALLOC`)

```
WOPASE/INSTALLOC LOCAL_PATH('/home/user/SIMPLE')
```

| Parameter | Description | Default |
|-----------|-------------|---------|
| **LOCAL_PATH** | Local IFS directory path containing `GUIDANCE.TXT` and `QCLSRC/BUILD.CLLE` (supports `.` for current directory) | *(required)* |
| **TGTLIB** | Target library for compiled objects (`*LOCAL_PATH` uses the leaf directory name in uppercase) | `*LOCAL_PATH` |

### Common Build & Execution Parameters

Both `INSTALL` and `INSTALLOC` share the exact same build, authority, and logging parameters:

| Parameter | Description | Default |
|-----------|-------------|---------|
| **TGTRLS** | Target release for compilation (`*CURRENT`, `*PRV`, or `VxRxMx`) | `*CURRENT` |
| **RUNUNDER** | Build user profile (`*WOPASE`, `*CURRENT`, or a specific profile name) | `*WOPASE` |
| **DEVOPT** | Development option (`N` = standard, `B` = build debug with `*PRINT` spool and `*SECLVL` log) | `N` |
| **LOGOUTPUT** | Job log output handling (`*PND`, `*SAME`, `*SYSVAL`, `*JOBLOGSVR`, `*JOBEND`) | `*PND` |
| **VERBOSE** | Verbose mode (`N` = off, `L` = logs manifest parsing and diagnostics to `QPRINT`) | `N` |

## How It Works

WOPASE consists of a command/orchestrator pair for each installation mode (`INSTALL` for GitHub, `INSTALLOC` for local IFS):

### 1. User-Facing Commands (`INSTALL.CMD` & `INSTALLOC.CMD`)

Provide prompted parameters with validation, special values, and F1 UIM help text (`QPNLGRP`) for 5250 sessions.

### 2. Orchestrators (`INSTALL.CLLE` & `INSTALLOC.CLLE`)

Receive parameters from the command, validate prerequisites (such as local directory accessibility for `INSTALLOC`), and spawn the core worker (`INSTALL_S` or `INSTALL_L`) as a separate process using the POSIX `spawnp()` API. They wait for completion with `waitpid()`, retrieve the spawned job information via `Qp0wGetJobID`, and clean up the child job log unless `DEVOPT(B)` or `VERBOSE(L)` is active.

### 3. Installer Engines (`INSTALL_S.CLLE` & `INSTALL_L.CLLE`)

Execute the core build pipeline:

1. **Fetch `GUIDANCE.TXT`** — `INSTALL_S` resolves `https://githubusercontent.com`, establishes a TLS session via GSKit, downloads `GUIDANCE.TXT`, and converts UTF-8 to EBCDIC via `iconv`; `INSTALL_L` reads `GUIDANCE.TXT` directly from `LOCAL_PATH` via `CPYFRMSTMF`.
2. **Process the manifest** — iterates over each line of `GUIDANCE.TXT`:
   - `*PREREQ` lines verify that a required library exists (`INSTALL_S` installs it if missing; `INSTALL_L` checks existence and read authority)
   - `*LANGUAGE` lines enable locale-specific `QCMDSRC` and `QPNLGRP` source subdirectories
   - `*OSRELEASE` (and `*OSVERSION`) lines enable OS-version-specific `QCLSRC` source subdirectories
   - All other lines load the corresponding source member into `QTEMP`
3. **Store in `QTEMP`** — writes each source member into the appropriate source physical file in `QTEMP`
4. **Compile and run `BUILD`** — compiles `QTEMP/QCLSRC(BUILD)` into a program, swaps to the `RUNUNDER` user profile if requested, and calls `BUILD` passing `DEVOPT`, `TGTRLS`, and `TGTLIB`

## The new RUNUNDER option

One of the concerns I received from \-welcomed\- early reviews was that the `QTEMP/BUILD` program, compiled in `QTEMP` from `QTEMP/QCLSRC/BUILD.CLLE` (of the package being installed), uses the authority of the profile that runs `WOPASE/INSTALL` or `WOPASE/INSTALLOC`. The suggestion to use a limited\-authority profile to run the installer in the first place was not a good one, especially because I am openly publishing **WOPASE** to promote **Source\-Level Distribution** for *IBM i* (as I did in the past with *PASERIE*).

In the PREFACE of the excellent **AUTOTOOLS** book by *John Calcote* (2010, 2020) the author clarifies the topic:

<cite>
"Source-level distribution relegates to the end user a particular portion of the responsability of software developent
that has traditionally been assumed by the software developer --namely, building products from source code.
But the end users are often not developers, so most of them won't know how to properly build the package.
The solution to this problem, from the early days of the open source movement, has been to make the package
build and installation processes as simple as possible for the end user so that he could perform a few
well-understood steps to have the package built and installed cleanly on his system" 
</cite>

This is why I have introduced support for **RUNUNDER** in both `INSTALL` and `INSTALLOC`.
Using the value `*CURRENT` works like `PASERIE/INSTALL`, executing the installation under the calling job profile.
The value `*WOPASE` (now the **default**) wraps the `QTEMP/BUILD` call inside profile-handle API calls (`QsyGetProfileHandleNoPwd` / `QsySetToProfileHandle` / `QsyReleaseProfileHandle`) so that object creation runs under the **WOPASE** user profile.

I suggest creating the `WOPASE` user profile this way:

```CL
CRTUSRPRF USRPRF(WOPASE) PASSWORD(*NONE) +
          STATUS(*ENABLED) USRCLS(*USER) SPCAUT(*NONE) +
          INLMNU(*SIGNOFF) INLPGM(*NONE) +
          LMTCPB(*YES) AUT(*EXCLUDE)
```

If the `WOPASE` user profile does not exist (or the caller does not have `*USE` authority to it), the installation will fail.


## WOPASE user profile's impacts on IFS handling

When a `QTEMP/BUILD` CLLE program uses the IFS and is submitted with `RUNUNDER(*WOPASE)` (**the default**), the `WOPASE` user profile requires a valid `HOMEDIR` in the IFS with ownership transferred to `WOPASE`.

## Activating authorization token (`WOPASE/INSTALL`)

To make `YOURGITPAT(*GETPAT)` work flawlessly when installing private or rate-limited GitHub repositories via `WOPASE/INSTALL`, create a Data Area named **GITTOKEN** in a library in your library list (or in `WOPASE` if not shared):

```
CRTDTAARA DTAARA(GITTOKEN) TYPE(*CHAR) LEN(40) TEXT('GitHub PAT for WOPASE') +
                           VALUE('your_40_character_github_pat_here')
```

Alternatively, you can customize `WOPASE/GETPAT` to return the appropriate GitHub PAT based on the current user:

``` CL
PGM PARM(&GITTOKEN)
DCL VAR(&GITTOKEN) TYPE(*CHAR) LEN(40)
RTVDTAARA DTAARA(GITTOKEN (1 40)) RTNVAR(&GITTOKEN)             
FINE: ENDPGM
```

## The GUIDANCE.TXT Manifest

The `GUIDANCE.TXT` file in the root of a repository or local project directory tells WOPASE what to load and how to build it.
Each line follows *a fixed-column format* (10+10+10+50 characters):

```
|  SRCFILE  |  SRCMBR   |  SRCTYPE  |  SRCDESC (text description)                    |
```

### Regular entries

```
QCLSRC    BUILD     CLLE      Build procedure
QCLSRC    MYPROGRAM CLLE      Main program
QCMDSRC   MYCMD     CMD       Command definition
QDDSPF    MYSCREEN  DSPF      Display file
```

Each entry causes WOPASE to load `SRCFILE/SRCMBR.SRCTYPE` and store it as member `SRCMBR` in source physical file `QTEMP/SRCFILE`.

### Special directives

```
*PREREQ   TMKMAKE                 AndreaRibuoli
```

Verifies that library `TMKMAKE` exists on the system before proceeding. If missing, `INSTALL` submits a recursive `WOPASE/INSTALL`, while `INSTALLOC` logs an error and exits.

```
*LANGUAGE 2932                    Italian
```

If the system's language feature code (from `QGPL/QSS1MRI`, overridable via `WOPASETEST`) matches `2932`, enables loading from a locale-specific subdirectory for subsequent `QCMDSRC` and `QPNLGRP` entries.

```
*OSRELEASE V7R5M0                IBM i 7.5
```

If the system's OS version (from `QGPL/QSS1MRI`, overridable via `WOPASETEST`) matches `V7R5M0`, enables loading from a version-specific subdirectory for subsequent `QCLSRC` entries.

### Writing a BUILD.CLLE

Every WOPASE-compatible repository or local package must include a `QCLSRC/BUILD.CLLE` member.
This program receives three parameters and handles the actual compilation of all objects into the target library:

```
PGM PARM(&DEVOPT &TGTRLS &TGTLIB)
DCL VAR(&DEVOPT) TYPE(*CHAR) LEN(1)
DCL VAR(&TGTRLS) TYPE(*CHAR) LEN(10)
DCL VAR(&TGTLIB) TYPE(*CHAR) LEN(10)
/* Your build logic here */
ENDPGM
```

The build program has full control over compilation strategy: it can use `CRTBNDRPG`, `CRTBNDCL`, `CRTSQLRPGI`, `TMKMAKE`, or any other approach appropriate for the package.


## Compatibility with PASERIE

WOPASE uses the same `GUIDANCE.TXT` format and the same `BUILD.CLLE` conventions as PASERIE.
Repositories already packaged for PASERIE will work with WOPASE (`INSTALL` and `INSTALLOC`) without modification.

If you are migrating from PASERIE, the only change is the command library:

```
/* Before (PASERIE) */
PASERIE/INSTALL REPO_OWNER(AndreaRibuoli) REPOSITORY(MYPACKAGE)

/* After (WOPASE) */
WOPASE/INSTALL REPO_OWNER(AndreaRibuoli) REPOSITORY(MYPACKAGE)
```

## Technical Details

WOPASE uses exclusively native IBM i APIs:

| Function | API Used |
|----------|----------|
| DNS resolution (`INSTALL_S`) | `gethostbyname`, `inet_addr` |
| TCP connection (`INSTALL_S`) | `socket`, `connect` |
| TLS/SSL (`INSTALL_S`) | GSKit: `gsk_environment_open`, `gsk_secure_soc_init`, `gsk_secure_soc_read`, `gsk_secure_soc_write` |
| Codepage conversion (`INSTALL_S`) | `QtqIconvOpen`, `iconv` |
| IFS path & file checks (`INSTALLOC`) | `access`, `getcwd`, `strlen`, `CPYFRMSTMF` |
| Memory management | `malloc`, `free`, `memcpy` |
| File I/O | `open`, `write`, `close`, `_Ropen`, `_Rreadn`, `_Rupdate` |
| Process & profile management | `spawnp`, `waitpid`, `Qp0wGetJobID`, `QsyGetProfileHandleNoPwd`, `QsySetToProfileHandle`, `QsyReleaseProfileHandle` |

No PASE programs, no QShell scripts, no external downloads are involved at runtime.

## Differences from PASERIE

| | PASERIE | WOPASE |
|---|---------|--------|
| **Runtime environment** | ILE + PASE | ILE only |
| **HTTPS client** | `libcurl` (via PASE) | GSKit + sockets (native) |
| **Local IFS installer** | `INSTALLOC` (PASE-backed) | `INSTALLOC` (100% native ILE) |
| **Bootstrap** | `bash` + `git clone` | *(native — TBD)* |
| **External dependencies** | `32-bit libcurl` | None |
| **Minimum IBM i version** | 5.4 (partial), 6.1+ | *7.3* *(7.1 via `V7R1M0` source overrides)* |
| **GUIDANCE.TXT format** | Same | Same |
| **BUILD.CLLE interface** | Same | Same |

## Author

**Andrea Ribuoli** — [andrea.ribuoli@yahoo.com](mailto:andrea.ribuoli@yahoo.com)

- GitHub: [https://github.com](https://github.com)
- Original project: [PASERIE](https://github.com)

## License

*MIT License*

