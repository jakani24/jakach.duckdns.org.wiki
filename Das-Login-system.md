<h2>Es gibt 2 Möglichkeiten, wie sich ein Benutzer einloggen kann.</h2><br>
<h3>Benutzername und Passwort:</h3>
Normalerweise wird sich der Benutzer via "https://jakach.duckdns.org/php/login/v3/login.php" einloggen.<br>
Dort wird nach Passwort und Benutzername gefragt.<br>
Diese daten werden später in derselben Datei ("html_for_git/php/login/v3/login.php") mit der Datenbank abgeglichen.<br>
Gleichzeitig wird in der Datenbank auch geprüft, ob der Benutzer gebannt ist oder nicht.<br>

`$sql = "SELECT id, username, password, role, color,banned,banned_reason  FROM users WHERE username = ?";`<br>
//<br>
`password_verify($password, $hashed_password);`<br>
//<br>
`if($banned!=1)`<br>
//<br>
Wenn das Passwort stimmt, wird der Benutzer je nach rolle zu "admin.php" oder "user.php" weitergeleitet.<br>
//<br>
`if($role=="admin")`<br>
`{`<br>
`   log_("$username logged in as admin","LOGIN:SUCCESS");`<br>
`   header("location:admin.php");`<br>
`}`<br>
`else`<br>
`{`<br>
`   log_("$username logged in as user","LOGIN:SUCCESS");`<br>
`   header("location:user.php");`<br>
`}`<br> 


<br>


<h3>Autologin:</h3>
<p>

</p>