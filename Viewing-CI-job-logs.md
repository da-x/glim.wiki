Glim doesn't not _directly_ implement a viewer for CI job logs. Also, to
complicate things, in addition, as of July 2022, Gitlab does not provide an API
for partially downloading job logs ([see
issue](https://gitlab.com/gitlab-org/gitlab/-/issues/216738)).

But don't lose hope - we can still make it work with Glim. Tune in.


## Step 1: configure an external program

### Using tmux

We can use [tmux](https://github.com/tmux/tmux/wiki) for this.

Under the glim source, there's a [helper script](https://github.com/da-x/glim/tree/main/helpers/job-mgmt.sh) that will spawn tmux windows with an auto-updating job log. The job log is downloaded to `/tmp`. The only dependencies to have this work is the script, `bash`, and `tmux`. 

You can copy the script to the same directory where `config.toml` is located.

Then, to configure glim to use the script, do something as:

```
open_job_command = "~/.config/glim/job-mgmt.sh tmux-split"
```

### Using `less`

Alternatively, we can also have `glim` spawn `less` in tailing mode on a job log and wait for to exit. The config is similar to the above, but we use the `tail-pager` sub-command for `job-mgmt.sh`, and the `open_job_terminal` option:

```
open_job_command = "~/.config/glim/job-mgmt.sh tail-pager"
open_job_terminal = "true"
```

## Step 2: use a Gitlab web session cookie "stolen" from a browser

This allows our helper script to download partial logs just like the web client does.

How to obtain this? In your browser, you need to click left to the URL and
retrieve the value of `_gitlab_session` cookie out of the session belonging to
the domain on which your Gitlab instance is hosted.

Take this string, and put it in Glim's configuration:

```
cookie = "a891bc7f17baf88164baf61010128a81"
```

NOTE: Once in awhile this cookie needs to be updated.
