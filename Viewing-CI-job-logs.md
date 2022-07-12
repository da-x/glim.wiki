Glim doesn't not implement a viewer for CI job logs. To complicate things, in addition, as of July 2022, Gitlab does not allow partially downloading job logs [see issues](https://gitlab.com/gitlab-org/gitlab/-/issues/216738).

To compensate over both of these issues, we need to do two things.

## Step 1: configure an external program

We can use [tmux](https://github.com/tmux/tmux/wiki) for this.

Under the glim source, there's a helper script that will spawn tmux windows with an auto-updating job log. The job log is downloaded to `/tmp`. The only dependencies to have this work is the script, `bash`, and `tmux. 

You can copy the script to the same directory where `config.toml` is located. 

Then, to configure glim to use the script, do something as:

```
open_job_command = "~/.config/glim/job-mgmt.sh tmux-split"
```


## Step 2: use a Gitlab web session cookie "stolen" from a browser

This allows us to download partial logs just like the web client does.

How to obtain this? In your browser, you need to click left to the URL and
and get out the value of `_gitlab_session` cookie out of the session beloning
to the domain on which your gitlab instance is hosted.

```
cookie = "a891bc7f17baf88164baf61010128a81"
```

NOTE: Once in awhile this cookie needs to be updated.
