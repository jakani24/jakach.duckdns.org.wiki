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
Je nachdem, ob der Benutzer beim letzten einloggen das Häckchen bei "keep me logged in" gesetzt hat, kann er autmoatisch eingeloggt werden.<br>
Hierfür wird er, sobald er eine beliebige Seite besucht als unangemeldet erkannt.<br>
Dies führt dazu, dass er zur Login Seite weitergeieitet und dort via autologin eingeloggt wird.<br>
Nur die "Login.php" sowie eine wenige andere Seiten unterstützen autologin.<br>
Deshalb kann es vorkommen, dass der Benutzer nach einer Session auf die Hauptseite und nicht auf die vorherige Seite geleitet wird.<br>
Das autologin system befindet sich in "html_for_git/php/login/v3/keepmeloggedin.php".<br>
Die Funktion heisst "logmein" und gibt je nach status "error1", "error2", "error3" oder bei Erfolg den Benutzernamen des Benutzers zurück und startet die Session.<br>

`$error=logmein($link);`<br>
`if($error!=="error1" && $error!=="error2")`<br>
`{`<br>
`    if($_SESSION["role"]==="admin")`<br>
`    {`<br>
`        header("LOCATION: admin.php");`<br>
`    }`<br>
`    else if($_SESSION["role"]==="user")`<br>
`    {`<br>
`        header("LOCATION: user.php");`<br>
`    }`<br>
`}`<br>

!!Obwohl im obigen code nicht nach "error3" geprüft wird, funktioniert das system, da die Session nicht gestarttet wurde.<br>
Dies heisst der User wird wieder nacht "login.php" weitergeleitet.<br>
Die "$link" Variable wird in "config.php" gesetzt und ist für die konektivität zwischen PHP und mysql zuständig.<br>
</p>