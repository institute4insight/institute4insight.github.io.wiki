You can transfer files between your local computer and the [[cluster|Analytics-Research-Cluster-(ARC)]] via the Secure File Transfer Protocol (SFTP).

There are a number of desktop applications that support SFTP. One of them, [FileZilla](https://filezilla-project.org/), is available for all major operating systems.

1. Download and install the desktop application for your operating systems from <https://filezilla-project.org/download.php?type=client>
2. Connect to the [VPN](https://technology.gsu.edu/technology-services/cybersecurity/virtual-private-network/)
3. Launch the application and enter the following information in the fields on top of the application window (see screen-shot below)
   - Host: `arc.insight.gsu.edu`
   - Username: your login user-name for ARC
   - Password: your login password for ARC
   - Port: leave blank or enter `22`
4. Click on "Quickconnect"

You will see your local files on the left and the remote directory on ARC on the right. Select and drag files from one side to the other.


![Filezilla screenshot](https://filezilla-project.org/images/screenshots/fz3_win_main.png)

### Other SFTP clients
- Command line tool `sftp` for Linux and Mac OS X
- [WinSCP](https://winscp.net/eng/index.php) for MS Windows

### Also read
- [[Login-with-SSH]]
- [[Password-less-SSH-Login]]