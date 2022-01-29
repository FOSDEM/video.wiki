#### Look at postgres db commands
<pre>sudo su - sreview
vi .psql_history
</pre>

#### Resetting a talk to preview state:
<pre>Update talks set state=preview where event=2 and ...</pre>

Restarting sreview on encode-master

#### Restarting sreview
The systemd unit file is not used. Sreview is running from screen sessions!