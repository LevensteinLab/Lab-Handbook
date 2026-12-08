# Getting access to the Misha HPC

As part of computational research, we will need to dispatch jobs to high-performance computing (HPC) clusters. Access to these clusters gives us stronger power for computationally-intensive tasks like training models. Running the same process on your local machine may take *much* more time.

To get started visit this page for [some info](https://docs.ycrc.yale.edu/clusters/misha/#access-the-cluster) about the HPC prepared by the Yale Center for Research Computing (YCRC) specifically for the Wu Tsai Institute. Please also review [this github repository](https://github.com/YaleWTI-CNMI/misha-2025-fall) with tutorials made by Ms. Ping Luo, a senior staff member who works in our center to manage cluster use. It has more comprehensive information than the preliminary tutorial below.

### Instructions

1. Fill out the [form](https://docs.google.com/forms/d/e/1FAIpQLSfLghL1gSHRkIQj73zPzvLCJ0sojm9aUHZLQGBD_auD054gqA/viewform?usp=send_form) to access the cluster, noting Dan as the PI from which to get access. You should get access in ~48 hours. 
2. Receive email from `hpc@yale.edu` with your username and instructions on how to login.
3. Choose login method. 
    1. Access to Misha is usually done through Secure Shell (SSH).
    2. Other clusters have a web interface for logging on (Bouchet, Grace, McCleary, and Milgram). Find the links for the platform, called Open OnDemand (OOD), [here](https://docs.ycrc.yale.edu/clusters-at-yale/access/ood/).
    3. Misha also has an Open OnDemand web portal, including a [Remote Desktop](https://docs.ycrc.yale.edu/clusters-at-yale/access/ood-remote-desktop/) app for programs that need a GUI. If the remote desktop is laggy, request more memory when you launch it.
4. (*First time login only*) Generate your public and private ssh keys. These keys are used to authenticate you during the remote login (i.e. they tell the cluster that you're you.). Keep the private key a secret!
    1. Instructions on how to do this can be found [here](https://docs.ycrc.yale.edu/clusters-at-yale/access/ssh/).
    2. Note: the example in the documentation uses the *RSA* encryption scheme, but using the `ssh-keygen` command on Macs without any additional argument will use the *Ed25519* encryption scheme. The key still works and will be stored in something like `id_ed25519.pub`.
        1. *Sidebar from Viggy: If you're interested in math, I'd highly recommend reading up on RSA. The RSA public/private key method works beause it's easy to multiply two large prime numbers together, but extremely hard to factor that product back into those primes!*
5. (*First time login only*) Upload your *public* key to the [SSH Key Uploader](https://sshkeys.ycrc.yale.edu/cgi-bin/sshkeys.py). This allows the cluster to associate it with your netID, which you use to sign in.
6. Login to the cluster.
    1. Use the Terminal:
        1. Type `ssh YOUR_NET_ID@misha.ycrc.yale.edu`. It will prompt you for your passcode. 
        2. After you provide it, it will ask you choose a second authentication option. 
        3. Type `1` to authenticate via a DUO push notification.
    2. Use your IDE:
        1. Open VSCode, and click the blue button in the bottom left corner of the screen. It looks like two chevron arrows pointing to each other.
        2. Click SSH, and Add New SSH Host
        3. Type `ssh YOUR_NET_ID@misha.ycrc.yale.edu`
        4. If it asks you for a config file, select the one with the `.ssh/` path (often the first option). This tells VSCode where to look for your private key (which is still protected by your passcode).
        5. Enter your passcode when prompted.
        6. Type `1` to send a DUO push notification, and accept it.
7. Submit jobs!
8. Type `exit` to close the connection.


### About the HPC

1. Consists of multiple groups of computers called **nodes**.
    1. Login node is shared between all users; handles all user logins and is usually excluded from running actual code jobs
    2. Compute nodes which are the majority of all the computers in the HPC; where the tasks are performed
        1. Can run both *interactive* and *batch* jobs on compute notes. Interactive jobs are processes in which you can interactively run programs on the computer, useful for debugging and/or coding. Batch jobs are non-interactive jobs that are run by the node and returned back to you. These can be parallelized, and will also run regardless of whether you are logged in or not.
        2. You can have at most 4 interactive sessions at once.
    3. Transfer nodes; used for transferring files, accessed via `ssh transfer`
2. HPC has multiple "partitions", which are used for different purposes. There are also special use nodes.
    1. `devel` : default for interactive jobs
    2. `day` : default for batch jobs
    3. `week`: default for long jobs (>24 hours)
    4. `gpu`: nodes with GPU access
    4. `bigmem`: nodes for jobs with large RAM/memory requirements
    5. `mpi`: for highly-parallelized code
    6. `pi_NAME`: PI and lab specific nodes available for purchace from YCPC

### QOS-Based GPU Allocation
By default, jobs are submitted with standard priority. This means that when cluster resources are scarce, these jobs can be preempted, or terminated, in favor of high-priority jobs. This isn't generally a problem for shorter jobs, but for long jobs that are resource-intensive, it may make sense to submit a high-priority job using a SLURM mechanism called QOS (Quality of Service). Our lab has a certain number of guaranteed resources which you can gain access by using the `--qos=qos_levenstein` along with `salloc` or `sbatch`. See the [Misha Guide](https://ood-misha.ycrc.yale.edu/public/misha/04-qos.html) for more info. It's also recommended to use checkpoints in case a job does get terminated.

### Why is my job stuck in the queue?
Misha is shared, and when it's busy, waits on `gpu`, `day` and even `week` can stretch to hours or days, even for jobs that only ask for one CPU and a few GB of memory. A few things that help:

* **Test in an interactive job, submit the long stuff.** Do debugging and short analyses in an interactive session (you usually get one much faster), and save batch jobs for things that are long, already tested, or run in parallel. `gpu_devel` is good for quick GPU tests.
* **Small networks often run fine on CPU.** Speed is basically the only difference. Watch out for errors when loading a checkpoint saved on GPU onto a CPU job, or vice versa.
* **Know about fairshare.** Job priority goes down when our *group* has used a lot of compute over the past few weeks, so a big sweep can push your (and your labmates') later jobs down the queue for a while. It recovers over time. `sprio -j JOBID` shows what's setting a pending job's priority, and `sshare -a -A GROUP` shows recent usage by group members. See the [YCRC fairshare docs](https://docs.ycrc.yale.edu/clusters-at-yale/job-scheduling/fairshare/) for details.
* **Request accurate time and resources.** Shorter, accurate walltime requests are more likely to get backfilled into gaps in the schedule, and bundling many similar jobs into a `dsq` job array helps too.
* **Use the lab QOS** (above) for long jobs that really matter.
* **If waits are unreasonable, email Ping** She can tell you whether it's general load or something about how your jobs are set up.

### Storage is shared

The lab's project storage on Misha is one shared allocation, and it fills up faster than you'd think (model checkpoints and intermediate outputs add up). When it's full, everyone's jobs start failing, not just yours. So:

* **Check it now and then.** `getquota` shows how much space you and the group are using.
* **Clean up as you go.** Delete old checkpoints, failed runs, and intermediate files you can regenerate. Doing a sweep after you finish a batch of experiments is much easier than doing one months later when you've forgotten what everything is.
* **Put large temporary files in scratch,** not project. Scratch is purged automatically after a while, so don't keep anything there you can't regenerate. See the [YCRC storage docs](https://docs.ycrc.yale.edu/data/hpc-storage/) for the details of each space.
* **If you really need more space, tell Dan.** We can ask YCRC about expanding the allocation, but it costs money, so cleaning up comes first.

### Cheat Sheet

* Interactive jobs:
    * `salloc` to submit interactive job. Flags:
        * `-p` or `--partition=` (default `devel`/interactive)
        * `-t` or `--time=` (DD-HH:MM:SS or DD-HH time limit)
        * `--mem-per-cpu=` (default 5gb per cpu)
    * `module load` to load common software
        * also `module list` to list available software
        * `module purge` to remove all currently loaded software

Example code:

```sh
salloc -t 1:00:00
module load miniconda
conda create -n env_name python=3.9 jupyter pandas
conda activate env_name
conda install pkg1 pkg2

module load miniconda 
conda activate env_name
```

* Batch jobs:
    * `sbatch` to submit batch job. Flags:
        * `-j` or `--job-name=` (job name)
        * `-o` or `--output=` (output file name)
        * `--mail-user` (email address to receive alerts about job completions, default: Yale address)
        * `--mail-type=ALL` (receive email notifs at beginning and end of job)
        * `--requeue` (automatically resubmit if your job gets preempted)
    * `squeue --me` (get status of all your submitted jobs)
    * `seff JOBID` (get job stats when done e.g. CPU usage, time run)
    * `scancel JOBID` (cancel job)
    * `htop -u NETID` (view all current processes under your name)

* Misc commands:
    * ` getquota` (see remaining storage)
    * `dsq` for large numbers of identical jobs

Example code:

```bash 
#!/bin/bash

#SBATCH -J example_job
#SBATCH -p dat
#SBATCH -t 12:00:00
#SBATCH --mail-type=ALL

module purge
module load miniconda
conda activate my_env

python my_python.py
```

### Example Use Case: Cloning Remote Repository
At first, attempting to clone a repository in the standard way (e.g. `git clone https://github.com/LevensteinLab/Lab-Handbook.git`) may not work. This is because GitHub doesn't know how to handle a request from a remote computer. You must first authenticate yourself. We can repeat the same process we used to authenticate ourselves for the cluster, but for GitHub, which offers the ability to add SSH keys.

1. While logged into the cluster, again run `ssh-keygen`. Click enter to accept the default directory for where the keys will be stored.
2. Choose a passphrase. You will need to remember this, as it provides access to your private key.
3. Navigate to that directory and open the public key. This may look something like:
    1. `cd /gpfs/radev/home/vv266/.ssh/` followed by 
    2. `cat id_ed25519.pub`
4. Copy that text and open your GitHub profile.
5. Navigate to **Settings** > **SSH and GPG keys** >  **New SSH key**. Then paste your public key into the box.
6. Return to the HPC and type `ssh -T git@github.com`. 
    1. After you type in your passphrase, you should see a message like `Hi vviggyy! You've successfully authenticated, but GitHub does not provide shell access.`
7. You should now be able to clone repositories into the HPC environment.
    1. When you want to do so, visit the repository website, click the green `<> Code` button, and tap "SSH" (NOT the HTTPS button!)
    2. Use this URL when cloning e.g. `git clone git@github.com:LevensteinLab/Lab-Handbook.git`
8. Set up a conda environment like above to run it!


### Job notifications (Slack & email)
Instead of running `squeue`, you can have a job ping you when it finishes or fails.

**Email** is built into SLURM — use the `--mail-user` / `--mail-type` flags from the cheat sheet above (e.g. `--mail-type=END,FAIL`). Note: For array jobs, `END`/`FAIL` send one email per array task, so it may be preferable to only add `--mail-type=FAIL` there so you don't get 50 emails.

**Slack** can be configured via [Webhooks](https://api.slack.com/messaging/webhooks):

1. **Create a webhook** (in a browser, not the desktop app): [api.slack.com/apps](https://api.slack.com/apps) → **Create New App** → **From scratch** → name it and pick the lab workspace → in the sidebar, **Incoming Webhooks** → toggle **On** → **Add New Webhook to Workspace** → choose a channel (you can send yourself a DM or add a private `#misha-jobs`) → **Allow**. Copy the URL (`https://hooks.slack.com/services/…`). *(If the "Add to Workspace" button is greyed out, your workspace requires a workspace admin to approve the app, but I was able to set it up without admin approval.)*

2. **Save it on Misha** — it's a write-secret, so keep it private and never commit it:
```bash
echo 'https://hooks.slack.com/services/T.../B.../...' > ~/.slack_webhook
chmod 600 ~/.slack_webhook
```

3. **Test from a login node** (no job needed):
```bash
curl -s -X POST -H 'Content-type: application/json' --data '{"text":"hello from Misha"}' "$(cat ~/.slack_webhook)"
```
A message in your channel means it works.

4. **Add to a SLURM script** — near the top, after `set -e`:
```bash
set -e   # so the script stops (and the fail alert fires) on the first error

# ── Slack notification ───────────────────────────────────────────────
WEBHOOK="${SLACK_WEBHOOK_URL:-$(cat "$HOME/.slack_webhook" 2>/dev/null || true)}"
slack() {
    [ -z "$WEBHOOK" ] && return 0
    curl -s -X POST -H 'Content-type: application/json' \
         --data "{\"text\":\"$1\"}" "$WEBHOOK" >/dev/null 2>&1 || true
}
trap 'slack "❌ ${SLURM_JOB_NAME} (job ${SLURM_JOB_ID}) FAILED on $(hostname)"' ERR
```
Then call `slack` wherever you want a ping:
```bash
slack "🚀 ${SLURM_JOB_NAME} started"
slack "✅ ${SLURM_JOB_NAME} finished"
```

* The `trap … ERR` auto-sends a failure alert if any command errors (relies on `set -e`).
* The webhook is read from `~/.slack_webhook` (or a `SLACK_WEBHOOK_URL` env var), so it stays out of committed scripts.
* **Array jobs:** add `[task ${SLURM_ARRAY_TASK_ID}]` to the messages, and use FAIL-only — a START/DONE per task means one message *per array task* (often hundreds).


### Reference:
* [Introduction to HPC Clusters (YouTube Video)](https://www.youtube.com/watch?v=SaiXaC0jRjE&t=2s) (1:16 hr workshop video going over SLURM and how to log-in)
* [Getting Started page](https://docs.ycrc.yale.edu/clusters-at-yale/)
* [Documentation Page](https://docs.ycrc.yale.edu). Submit help requests or attend drop-in office hours (via Zoom) on **Wednesdays at 11am-12pm**
* Check out info on all clusters offered by the [YCRC](https://docs.ycrc.yale.edu/clusters/). They're named after famous academics.
* Any potential system outages can be checked [here](https://research.computing.yale.edu/system-status).
* [Common SLURM commands](https://docs.ycrc.yale.edu/clusters-at-yale/job-scheduling/) for interacting with jobs and the scheduler
* [YCRC HPC Policies](https://research.computing.yale.edu/computing-resources/hpc-policies) (*make sure to read this before requesting an account*)
