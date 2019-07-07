# SCP to Remote Server
Instead of using tar to write to your local disk, you can write directly to the remote server over the network using ssh.

        server1$ tar -zc ./path | ssh server2 "cat > ~/file.tar.gz"

Any string that follows your "ssh" command will be run on the remote server instead of the interactive logon. You can pipe input/output to and from those remote commands through SSH as if they were local. Putting the command in quotes avoids any confusion, especially when using redirection.

You can also extract the tar file on the other server directly:

        server1$ tar -zc ./path | ssh server2 "tar -zx -C /destination"

Note the seldom-used -C option. It means "change to this directory first before doing anything."

If you want to "pull" from the destination server:

        server2$ tar -zx -C /destination -f <(ssh server2 "tar -zc -C /srcdir ./path")

or

        server2$ ssh server2 "tar -zc -C /srcdir ./path" | tar -zx -C /destination

Using Rsync

        server1$ rsync -az ./path server2:/destination/

Alternately, you may want to consider piping to gzip yourself (rather than using the -z option) so that you can specify a compression level. It's been my experience that on fast network connections with compressible data, using gzip at level 2 or 3 (the default is 6) gives the best overall throughput in most cases. Like so:

        server1$ tar -c ./path | gzip -2 | ssh server2 "cat > ~/file.tar.gz"

