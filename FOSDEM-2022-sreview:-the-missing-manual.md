Look at how to reset files in postgres db:
<pre>sudo su - sreview
vi .psql_history
</pre>

Resetting a talk to preview state:
<pre>Update talks set state=preview where event=2 and ...</pre>