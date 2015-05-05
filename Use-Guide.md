The application Monitool is made for measuring load of computer components such as cpu, memory, disk. It gathers data about using of them and allows end user to monitor which of them are too much loaded.
Before start using this application you must register an account. 

![Log in form](http://fotoo.pl//out.php?i=986651_scr1-1.png)

To do this you have to open web application and then you will see login form and button with label 'Sign up!' (1). 
When you click this button you will be redirected to page with register form. 

![Register form](http://fotoo.pl//out.php?i=986659_scr1-2.png)

You have to fill it with requested data:
1. email address which will be used to login to application (2.1),
2. password to your new account (2.2),
3. the same password as before (2.3).

![Log in form](http://fotoo.pl//out.php?i=986658_scr2-1.png)

After pushing button with label 'Sign up' (2.4) your account will be created if all data are valid.
From this page you can also go back to login form by clicking button with 'Sign in' label (2.5)
After successful account creation you will be redirected again to login form, where using email address (3.1) and password (3.2) given while registering you can logged  into your account after click 'Sign in' button (3.3). 

![Dashboard](http://fotoo.pl//out.php?i=986657_scr3-1.png)

After logged in, in the right corrner you will see your account name (4.1), authentication token (4.2) and button to log out (4.3).
On this page you will also see one of the main part of application, which is table with data from sensors (4.4). 
Above this table there are two buttons (4.5) which are used to change between table of simple and complex measurements. First one contains data gathered from sensors continuously with some interval, in second you can see list of complex measurements created by users.
First column of table with simple measurements contains name of sensor providing data for row. In next three columns there are respectively usage of cpu, memory and disk in percentage. Second to last column contains date when measure was taken.
Table with complex measurements list contains columns with name of complex measurement, name of host from which data is used to calculate measurement, period of measurement and interval between them.
Under these tables there are buttons to change data page shown in active table (4.6) and input to select number of rows in table (4.7).

![Dashboard - simple measurement](http://fotoo.pl//out.php?i=986656_scr4a-1.png)

To the right of these tables there are panel where you can find one or two forms which can be changed using buttons above them (5.1, 6.1). Number of forms depends on which table is active – when table with simple measurement is active there is only one form used to filter data shown in that table, otherwise you can see two buttons, first used to filter table data and second to show panel with form to create new complex measurement. 
Searching form consist of input to type name or fragment of name (5.2) of host which you looking for and selectable list (5.3) of all hosts where you can select one which you want. If you are searching simple data you will see also two input with calendar icons (5.4, 5.5) which allow you to choose range of date for searching and checkbox (5.6) checking which causes that today's date will be upper bound of date range. After typing or selecting host to get desirable data you should push the button with label 'Search' (5.7). 

![Dashboard - complex measurement](http://fotoo.pl//out.php?i=986655_scr5.png)

When you want to create complex measurement you should click 'Create complex stat' button (6.1) to show appropriate form. In this form you must select host (6.2) from which data will be used to calculate measurement, name (6.3), period (6.4) and interval (6.5) of new measurement. Confirm creation of new complex measurement by clicking 'Create' button (6.6).
Each row in both data table contains button with eye icon (5.8, 6.8), it is used to go to page with detailed information about sensor related to selected row. In addition to this button in table with complex measurement you can see button with trash icon (6.7), but only if related measurement was created by you. This button allows you to delete complex measurement.

![Simple measurement detail](http://fotoo.pl//out.php?i=986654_scr7.png)

Button with eye icon in base measurement (5.8) redirecting you to page where you can find table (7.1), almost the same as on previous page, containing components load and date of measurement. There is also form to filter data with selectable host list (7.2), two calendar inputs (7.3, 7.4) to select date range, checkbox (7.5) to make today date upper bound of range and 'Search' button (7.6).
Under search form there is panel with three buttons (7.7) and chart (7.8). Buttons are used to change data shown on the chart between usage of cpu, memory and disk. 
In right top corner, under 'Logout' button, you can find button with 'x' symbol (7.9) which redirect you back to previous page.

![Complex measurement detail](http://fotoo.pl//out.php?i=986652_scr9.png)

When you click button with eye in complex measurement table you will be redirecting to similar page, but instead of filtering form you will see measurement details such as name, period and interval. Everything else is the same as on simple measurement detail page.
Data in charts and tables on both detailed pages are refreshed every 5 second.