## Website design
Our website was built with PHP and MYSQL and used ajax technology, html, javascript, google api maps and XML.
Originally design by separating the fixed variable parts.
The page follows the following design

![](https://goo.gl/photos/3rKh9X7z6YsX5RW58)

So every page starts with the following  includes:
include ("up.php");
include ("menu.php");
include ("main.php");
include ("down.php");

The up has the banner and the link to the database.
The menu according to the user distinguishing which menu display
The main part is changed each time according to the page
The down makes closures of tags that have been left open from the previous parts as div, body, html.

The up is the most essential part because there the login to the page and determines the session elements to keep.
So the file up.php is below and shown bevause it is the most important file of our application.

    <?php
    session_start();
    ?>
    <html>
    <header>
    <?php
    // syndesi me tin vasi
    mysql_connect("localhost","root","");
    mysql_select_db("citybase");

    // orismos oti tha xrisimopoiisoume utf8 synolo xaraktirwn stin epikoinwnia me tin vasi
    mysql_query("set name 'utf8'");

    // an exei ginei logout tote midenise ta stoixeia tou session pou kratame
    // ta stoixeia pou kratame einai to $_SESSION[login] pou einai 0 an den exoume syndethei
    // kai 1 an exoume syndethei, to $_SESSION[email] pou einai poios xristis exei syndethei
    // to $_SESSION[type] pou einai guest an einai episkeptis, user an einai aplos eggegramenos xristis
    // admin an einai diaxeiristis

    if(isset($logout))
    {
        $_SESSION['login']=0;
	$_SESSION['email']='';
	$_SESSION['type']='guest';

    }

    // an einai den exei oristei session login (diladi exoume mpei gia proti fora stin selida)
    // tote orizoume tis parametroys opos kai sto logout
    if (!isset($_SESSION['login']))
    {
	    $_SESSION['login']=0;
	    $_SESSION['email']='';
	    $_SESSION['type']='guest';
    }

    // an o xristis exei symplirwsei tin forma tou login kai exei patisei to pliktro lgbutton (selida main.php)

    if (isset($_POST['lgbutton']))
    {

    // tote trexoume ena erotima me ta stoixeia email kai password gia na doume an yparxei o xristis
    $sql="select * from users where email='$_POST[email]' and password='$_POST[password]'";

    // ekteloume to erwtima
    $res=mysql_query($sql);

    // an o xristis yparxei tote
    if (mysql_num_rows($res)>0)
    {

    // pernoume ta stoixeia tou kai kanoume to $_SESSION[login]=1 , kratame to email kai to user_type
      $row=mysql_fetch_array($res);
      $_SESSION['login']=1;
      $_SESSION['email']=$_POST['email'];
      $_SESSION['type']=$row['user_type'];
  
    }
    else
    {
	    // allios kratame pali ta stoixeia opos sto logout
	     $_SESSION['login']=0;
	     $_SESSION['email']='';
	     $_SESSION['type']='guest';
    }
    }


    // parakatw leme oti i selida einai utf8 kodikopoiisi
    // syndeoume me to arxeio css.css pou einai gia tin morfopoiisi tis selidas
    // syndeoume me tis vivliothikes tou google maps
    // syndeoume me to arxeio myjavascript.js pou afora ta javascript pou xrisimopoioume genika ston kodika mas
    // emfanizoume to banner to opoio an patame pano tou mas paei stin arxiki selida

    ?>
    <meta charset="utf-8">
    <link href="css.css" rel="stylesheet">
      <script src="https://maps.googleapis.com/maps/api/js?v=3.exp&sensor=false"></script>
    <script src="myjavascript.js"></script>
    </header>
    <body>
    <div id=banner>
    <a href='index.php'><img src="logo.jpg" width=100% ></a>
    </div>

## The database

Our database consists of four tables.
The table of users (USERS), a table of categories (KATIGORIES) the references table (ANAFORES) and the table of photographs (PHOTOGRAFIES).


    CREATE TABLE IF NOT EXISTS `users` (
      `email` varchar(100) NOT NULL,
      `password` varchar(100) NOT NULL,
      `onoma` varchar(200) NOT NULL,
      `phone` varchar(50) NOT NULL,
      `user_type` varchar(100) NOT NULL,
      PRIMARY KEY (`email`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

Στον τύπο user_type βάζουμε admin ή user ανάλογα με το τι είναι ο χρήστης δηλαδή αν είναι διαχειριστής ή εγγεγραμμένος χρήστης.
Τον πίνακα των κατηγοριών τον συμπληρώνει μόνο ο διαχειριστής και δίνει απλά κατηγορίες που πρέπει να είναι μοναδικές. Ο πίνακας των κατηγοριών έχει μόνο ένα πεδίο κειμένου. Η εντολή δημιουργίας του είναι η παρακάτω:

    CREATE TABLE IF NOT EXISTS `katigories` (
      `onoma_kat` varchar(100) NOT NULL,
      PRIMARY KEY (`onoma_kat`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

Ο πίνακας αναφορών είναι όπως και στο διάγραμμα ER και η εντολή δημιουργίας του είναι η παρακάτω:

    CREATE TABLE IF NOT EXISTS `anafores` (
       `id` int(11) NOT NULL AUTO_INCREMENT,
       `x` double(10,10) NOT NULL,
       `y` double(10,10) NOT NULL,
       `lythike` int(1) NOT NULL,
       `perigrafi` varchar(3000) NOT NULL,
       `lysi` varchar(3000) NOT NULL,
       `hmer_katag` date NOT NULL,
       `hmer_lysi` date NOT NULL,
       `emai_user` varchar(100) NOT NULL,
       `email_admin` varchar(100) NOT NULL,
       `onoma_kat` varchar(100) NOT NULL,
       PRIMARY KEY (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;

Επίσης ο πίνακας των φωτογραφιών είναι ο παρακάτω:

    CREATE TABLE IF NOT EXISTS `photografies` (
      `onoma_arxeiou` varchar(100) NOT NULL,
      `id_anaforas` int(11) NOT NULL,
      PRIMARY KEY (`onoma_arxeiou`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;