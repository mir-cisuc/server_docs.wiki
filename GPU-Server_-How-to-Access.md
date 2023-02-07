# How to Access
To access the server you will need and user and pwd and use the DEI VPN (check helpdesk instructions).
You can enter either by Remote Desktop or SSH.

## Remote Desktop
Use any client and enter your credentials (Windows Remote Desktop Connection, Linux/OSX check Remmina).

## SSH
Just use a terminal and do `ssh <username>@welmo.dei.uc.pt`. You may want to use SSH Key-based auth later on (instead of entering the pwd every time).

## Web-base collaborative interface
TO DO: Install Google colab-like tools for exploration?

## File transfer
You can transfer files to/from the server simply by using the command line (google `scp`) or using an SFTP client such as FileZilla. To use FileZilla enter your username and password, the server address (welmo.dei.uc.pt) and select port 22.

## How to Use
The typical usage is probably:

0. Prepare and test your scripts / experiments locally (your pc)
1. Connect to the server
2. Transfer files and data
3. Start your experiments (without using all GPUs or CPUs)
4. Let it run, log out if needed
	* Make sure your work keeps going
	* If you want, use a notification system (e.g., [MLNotify](https://mlnotify.aporia.com/))
5. Get back to the server and check your results

You are free to edit and use the server in other ways, e.g., Remote Desktop - but it will probably lag a bit.

# Useful commands and tools
Several tools are installed to help your work, namely:

## htop - an interactive process viewer
Just run `htop` so you can check who is running what, cpu and ram usage. Exit with <kbd>F10</kbd> or <kbd>Ctrl</kbd> + <kbd>C</kbd>.

![htop screenshot](https://github.com/mir-cisuc/docs/raw/main/img/htop.png?raw=true "htop screenshot")

Alternatively, you can use `btop`.

![btop screenshot](https://github.com/mir-cisuc/docs/raw/main/img/btop.png?raw=true "btop screenshot")

## NVTOP - GPUs process monitoring for AMD, Intel and NVIDIA
Use `nvtop` to check which GPUs are free, and what is running in each one. You can use `nvidia-smi` to list all GPUs and check driver/cuda version. 

![nvtop screenshot](https://github.com/mir-cisuc/docs/raw/main/img/nvtop.png?raw=true "nvtop screenshot")

## nohup - no hangup linux command
Normally tasks running using SSH / terminal will quit on exit. Several solutions exist, a simple one is the `nohup` command which executes another command, and instructs the system to continue running it even if the session is disconnected. The output will by default go to `nohup.out` (read the docs).

Typical usage is:

0. Prepare your script/experiment
1. Run it with `nohup mycommand &> outputfile &`
   * Get the PID (or check later under htop) so you can `kill -9 <PID>` if the experiment goes wrong.
2. Log out and come back later to check the result

![nohup screenshot](https://github.com/mir-cisuc/docs/raw/main/img/nohup.png?raw=true "nohup screenshot")

## Check logged in users
You may check who is logged in by using `w`, `who`, `ps -ef | grep gnome-shell` or `ps -ef | grep xorg`.