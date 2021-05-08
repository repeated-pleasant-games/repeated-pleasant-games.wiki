# What

A chroot jail is a virtual file system that changes a user's root directory. For GitHub Actions, we employ a chroot jail that limits the user `github` (used by GitHub Actions to perform deployments) to the contents of the `/home/github/jail` directory on the Repeated Pleasant Games VPS.

# Why

Repeated Pleasant Games is hosted on it's own VPS. This means that deployment from GitHub Actions can only happen via SSH. Since the RPG VPS can only be SSH'd via SSH keys, this can be risky, since we need to store the private key on GitHub as a secret. Any malicious actor who has access to the settings panel of this repository, or who has compromised GitHub's servers, would be able to access this key and log into the server.

To mitigate the risk in this scenario, we use a chroot jail. The chroot jail limits the attacker to a sub-directory of the VPS's filesystem, in which we can control the attack surface.

# How

GitHub Actions logs into the VPS as the `github` user. This user is chroot'd by `sshd`, where the chroot directory is `/home/github/jail`. This chroot jail has a limited command set:

| Command | Purpose | Vulnerable (GTFOBins) | Secured |
|:-------:|:--------|:---------------------:|:-------:|
| `ash` | Login shell. Provides basic shell command built-ins. | [❗](https://gtfobins.github.io/gtfobins/ash/) | ✅ |
| `git` | Manipulate git repositories in the chroot jail. | [❗](https://gtfobins.github.io/gtfobins/git/) | ✅ |
| `less` | Show contents of file. Required by `git`. | [❗](https://gtfobins.github.io/gtfobins/less/) | ✅ |

The chroot is not fully isolated from the containing file system, however. The `github` user still needs to be able to perform it's task of deploying code. To do so, the directory `/home/github/jail/srv/www/` (`/srv/www/` from inside the jail) has been simlinked as `/srv/www/`, allowing anything that has been placed in that directory to be served to the outside world.

## Security Measures in Place

### Chroot Jail

The chroot jail in itself mitigates most risks associated with the provided commands. For instance, most of the exploits for `git` and `less` involve potentially performing writes and/or reads with permissions higher than those of the invoking user. Since the chroot jail contents are curated to be the barest minimum necessary to perform the deployment tasks, the risk of manipulating files to disrupt the server or gain higher privileges is mitigated.

Additionally, new shells open inside the chroot jail. This means that any attempt to start a new `ash` shell will not result in exiting the jail.

### Limited Command Set

Many potential exploits with `git` require the availability of other commands such as `sudo`, `ln`, `cp`, `mv`, `mktemp`, etc... These commands are purposefully omitted a) because they are currently not necessary for deployment, and b) because they can be used to escalate privileges.

In addition to preventing `git` exploits, the limited command set also makes it impossible to run shell scripts (or other scripts, such as Python, JavaScript, Perl, etc...), despite having the ability to clone arbitrary repositories into the home directory.

#### Shell Built-Ins Have Been Aliased to No-Ops

Built-in shell commands, such as `echo`, `kill`, and `jobs` have been aliased to no longer be called. This breaks shell scripts, and prevents the leakage and manipulation of environment variables. `alias` itself has been aliased to a no-op, preventing the creation of new aliases.

### Blocking Direct Execution of `ash`

The command `ash` have been aliased to `printf ''`. This prevents the `github` user from starting an `ash` shell. **This does not prevent `/bin/ash` from being invoked!**

### SUID Permissions Revoked

All binaries in the chroot jail lack the SUID permission. This prevents exploitation of SUID permissions to gain privileged access to the file system. These exploits affect only `less` and `git`.

### Minimal Shared Libraries

All shared libraries (`*.so`) included in the chroot jail are only those that are required for `ash`, `git`, and `less` to function. Thus, attempts to clone repositories that contain scripting runtimes like Python, Perl, or Node, will still fail to execute if they are not statically compiled.

## Known Vulnerabilities

### Cloning Static Runtimes and Exploits

Currently, a malicious actor could use `git` to clone a remote repository containing an exploit script and self-contained, statically compiled runtime. There is nothing that stops them from using these scripts to potentially achieve elevated access to the chroot jail and breaking out.

Currently the only defense against this vulnerability is the secrecy of the private key used to SSH into the VPS.

# Future Directions

We could remove the need for a chroot jail by creating an event hook hosted on the server. The event hook would be triggered via the deployment workflow.