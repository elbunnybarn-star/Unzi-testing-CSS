# Unzi-testing-CSS
/* FONTS */
@import url('https://fonts.googleapis.com/css2?family=Fondamento:ital@0;1&display=swap'); /*Headers*/
@import url('https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap');/*Body*/
@import url('https://fonts.googleapis.com/css2?family=Kumar+One+Outline&display=swap'); /*DEN NAME*/

/* BACKGROUND IMAGE */
body {
	background-image: url(''),url("https://i.postimg.cc/htD2wBh9/IMG-5311.webp"); 
	background-size: 30%, cover;
	background-repeat: repeat, no-repeat;
	background-position: center, center;
}

/* CURSOR */
* {
	cursor: url('http://www.rw-designer.com/cursor-extern.php?id=30682'), progress !important;
}
h1 {
  font-family: 'Kumar One Outline';
  font-size: 50px;
  text-align: center;
  color: #EAF2FB;
  text-shadow: 0 0 12px #8FA8C4;
  transition: .5s ease-in;
  text-transform: uppercase;
  letter-spacing:3px;
}
#main h1:hover{
  letter-spacing:4px;
  text-shadow: 0 0 18px #EAF2FB;
  transition-duration: 1.5s;
  color: #FFFFFF;
}
/*Mailbox Badge*/
.badge-danger {
    color: #121406;
    background-color: #AD9052;
    border-radius: 100px;
    font-family: 'Times New Roman';
    text-shadow: none;
}

.breadcrumb::after /*Author Credit*/ 
{
    content:'CSS by #205551';
    position:absolute;
    right:35px;
    font-weight: bold;
    color: #182332;
    font-family: 'Times New Roman';
}

/* Main */
#main{
 background-image: url('');
 background-color: rgba(10, 15, 24, 0.90) !important;
 color: #EAF2FB !important;
 border-radius: 10px;
 border: 3px solid #4B637F;
  transition: .5s ease;
  font-family: 'Barlow Condensed';
  letter-spacing: 1px;
  font-size: 15px;
}

#sidebar {
  	background-color: transparent;
}

/* Links */ 

a:link, a:visited {
  color: #182332 ;
  text-shadow: 1px 0px 1px #000;
  letter-spacing: 1px;
  font-weight: bold;
  font-size: 14px;
}
a:hover {
  color: #FFFFFF;
  text-shadow: 0 0 6px #EAF2FB;
}
/* Top Behind Den,Crossroad,etc. */
#header .navbar-main {
	background: transparent;
}
/*SC and GC icons*/

.icon-beetle-gold,
.icon-gold-cone {
	filter: saturate(30%);
}

.icon-beetle-silver,
.icon-silver-cone {
	filter: saturate(30%);
}
/*DEN, CROSSROAD, ETC */
#header .navbar-main .nav-link, #header .navbar-main .nav-link .fa {
	color: #110C05;
	text-shadow: 2px 0px 2px #000;
	font-size: 22px;
	font-family: 'Kumar One Outline';
	letter-spacing: 1px;
	text-transform: Capitalize;
}
#header .navbar-main .nav-link .fa {
  display: none;
}
#header .navbar-main .nav-link:hover, #header .navbar-main .nav-link:hover .fa{
	color: #FDB034;
	text-shadow: 2px 0px 2px #744801;
	text-decoration: none !important;
	transition-duration: .5s ease-in;
	letter-spacing: 1px;
}
#footer .copyright{
  color: white;
}
img.timeOfDayIcon, img.weatherIcon, img.seasonIcon {
  filter: sepia(100%);
}
/* Welcome back */
.navbar-status
{
   background-color: rgba(15,22,33,.85) !important;
  color: #F4C694 !important;
  border-radius: 20px;
  border: 3px outset #110C05;
  transition: .5s ease;
  font-family: 'Barlow Condensed';
  letter-spacing: 1px;
  font-size: 15px;
  font-weight: bolder;
} #header .navbar-status a {
    color: #F4C694;
    text-shadow: 2px 0px 2px #504226;
} #header .navbar-status a:hover {
  color: #FDCE9A;
  text-shadow: 2px 0px 5px #FDCE9A;
}
.btn-group-vertical>.btn, .btn-group>.btn /* Username in that bar */ {
    color: #D48023 !important;
    font-size: 18px;
    background: transparent;
}
/* home, username, pack */
#header .breadcrumb-nav {
  background-color: transparent;
  border-radius: 5px;
}
.breadcrumb-item.active {
	color: #42220F;
	font-family: 'Barlow Condensed';
}

#bookmarkPage.fas.fa-bookmark.text-danger /* Bookmark Icon */ {
  color: #FCCE78!important;
}

/* ALERTS AND BUTTONS */
.alert-success {
	background-image: url(''),url('https://www.transparenttextures.com/patterns/shley-tree-2.png');
background-color: rgba(52, 36, 15, 0.5);
	background-size: 10%, 30%;
	background-repeat:  repeat, repeat;
	background-position: right, center;
  color: #846040!important;
  border-radius:50px;
  border-collapse: separate;
 border: 3px outset #110C05;
  transition: .5s ease;
  box-shadow: 0 0 10px #846040;
   text-shadow: 2px 0 2px #110E08;
  text-align: center;
  font-weight: bold;
    letter-spacing: 2px;
}

.alert-danger {
	background-image: url(''),url('https://www.transparenttextures.com/patterns/shley-tree-2.png');
background-color: rgba(52, 36, 15, 0.5);
	background-size: 10%, 30%;
	background-repeat:  repeat, repeat;
	background-position: right, center;
  color: #846040!important;
  border-radius:50px;
  border-collapse: separate;
 border: 3px outset #110C05;
  transition: .5s ease;
  box-shadow: 0 0 10px #846040;
   text-shadow: 2px 0 2px #110E08;
  text-align: center;
  font-weight: bold;
    letter-spacing: 2px;
}
.alert-info {
	background-image: url(''),url('https://www.transparenttextures.com/patterns/shley-tree-2.png');
background-color: rgba(52, 36, 15, 0.5);
	background-size: 10%, 30%;
	background-repeat:  repeat, repeat;
	background-position: right, center;
  color: #846040!important;
  border-radius:50px;
  border-collapse: separate;
 border: 3px outset #110C05;
  transition: .5s ease;
  box-shadow: 0 0 10px #846040;
   text-shadow: 2px 0 2px #110E08;
  text-align: center;
  font-weight: bold;
    letter-spacing: 2px;
}
.alert-warning {
	background-image: url(''),url('https://www.transparenttextures.com/patterns/shley-tree-2.png');
background-color: rgba(52, 36, 15, 0.5);
	background-size: 10%, 30%;
	background-repeat:  repeat, repeat;
	background-position: right, center;
  color: #846040!important;
  border-radius:50px;
  border-collapse: separate;
 border: 3px outset #110C05;
  transition: .5s ease;
  box-shadow: 0 0 10px #846040;
   text-shadow: 2px 0 2px #110E08;
  text-align: center;
  font-weight: bold;
    letter-spacing: 2px;

}
.alert-danger .alert-link, .alert-info .alert-link, .alert-success .alert-link, .alert-warning .alert-link {
  color: #FDCE9A;
}
/* DEN/PROFILE */
.nav-tabs /* Section containing the Den and Profile buttons */ {
    justify-content: center;
    border-bottom: none;
    background: transparent;
    border-radius:5px;
}
.nav-tabs .nav-link /* Individual Den and Profile buttons */ {
     background-color: rgba(83, 58, 35, 0.6);
    color: #AD9052;
    border-radius: 20px 20px 0px 0px;
  	text-shadow:0 0 1px rgba(35, 40, 35, 1);
	  transition-duration: .5s;
    border: 4px double #120D08;
}
.nav-tabs .nav-link:hover /* Hover of inactive button */ {
   background-color: rgba(116, 81, 49,0.8);
    color: #AD9052;
  	text-shadow:0 0 1px rgba(35, 40, 35, 1);
	  transition-duration: .5s;
    border: 4px double #120D08;
    box-shadow: 0 0 10px #745131;
}
.nav-tabs .nav-link.active /* Link of the page being viewed */ {
    background-color: rgba(83, 58, 35, 0.6);
    color: #AD9052;
     border-radius: 20px 20px 0px 0px;
  	text-shadow:0 0 1px rgba(35, 40, 35, 1);
	  transition-duration: .5s;
    border: 4px double #120D08;
    
}.ml-2, .mx-2 /*Murdered Melvin*/{
  opacity: 0%;
}
/*Replace Melvin's Body*/
@media (min-width: 768px) {
#sidebar .multi-column::before{
  content: "";
  display: block;
  position: absolute;
  top: -58px;
  filter: sepia(90%)brightness(80%);
  left: 15px;
  width: 410px;
  height: 200px;
  background-size:20% !important;
  background: url('https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/56eb57a3-e678-40ad-ac3c-5c26becf50eb/dbqezrg-6c797bc7-6481-41f8-a583-4a8d781675e2.png?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7InBhdGgiOiIvZi81NmViNTdhMy1lNjc4LTQwYWQtYWMzYy01YzI2YmVjZjUwZWIvZGJxZXpyZy02Yzc5N2JjNy02NDgxLTQxZjgtYTU4My00YThkNzgxNjc1ZTIucG5nIn1dXSwiYXVkIjpbInVybjpzZXJ2aWNlOmZpbGUuZG93bmxvYWQiXX0.4dFMJLqIdicPShtVMKodYa1ygJr9x6fbfXZS4sLm0uY') no-repeat center center;
  z-index: 1;

  pointer-events: none;
}}
@media (max-width: 767px) {
#sidebar .multi-column::before{
  display: none;
}}


/* Sidebars */


/*Completed Mission Color*/
.text-success {
    color: #D48023 !important;
}
#sidebar .card {
  background-color: rgba(17, 12, 5, 0.8) !important;
  color: #AD9052 !important;
  border-radius: 10px;
 border: 3px outset #110C05;
  transition: .5s ease;
  font-family: 'Barlow Condensed';
  letter-spacing: 1px;
  backdrop-filter: blur(1px);
  font-size: 10px;
}
/* Table 1 */
.table {
  background-color: rgba(178, 128, 81, 0.4);
  border:none;
  border-radius:5px;
  box-shadow:0 0 6px #745131;
}

/* Leader,Cave*/
.table th {
	background-image: url('');
	background-size: 40%;
	background-repeat: no-repeat;
	background-position: center;
	background-color: #322315;
  color: #AD9052;
  font-size: 20px !important;
  font-family: 'Barlow Condensed';
  border-bottom: 5px dotted #735030;
  border-radius:5px 5px 0px 0px;
}

#lblPackLeaderTitle {
  color: #745131 !important;
  font-family: 'Fondamento';
}

/* Caves */
.table th a {
	color:#AD9052;
	font-family: 'Fondamento';
	font-size: 35px;
}

.table th a:hover {
	color: #CBB890;
	text-shadow:0 0 2px rgba(35, 40, 35, 1);
}
.border-none .card 
{
    background-color:transparent !important;
}
/* LEAD AND FEATURED WOLF */
/*Lead Border Option*/
	#main .table .card.mb-3 a:before {
		content: '';
		background-image: url('');
		background-size: 99% auto;
		filter: brightness(70%);
		background-repeat: no-repeat;
		display: inline-block;
		width: 200px;
		height: 700px;
		top: -20%;
		left: -6%;
		position: absolute;
		pointer-events: none;
		z-index: 1 !important;
	}

	@media (max-width: 768px) {
		#main .table .card.mb-3 a:before {
			width: 250px !important;
			top: 30%;
			left: -13%;
			position: absolute;
		}
	}

	.col-sm-7 div.card.mb-3 {
		background: none !important;
		margin-top: 20px !important;
	}



	@media (max-width: 768px) {
		.order-xl-9 {
			max-width: 420px;
			margin: 30px;
		}
	}

	.order-xl-9 td.b {
		width: 190px;
		text-align: right;
	}

	i.fas.fa-question-circle {
		display: none;
	}

	#img .featured-wolf {
		width: 179.75px !important;
		border: solid 3px #C98FF2;
		border-radius: 15px;
		transition: filter 1s ease-in-out;
	}

	.featured-wolf img:hover {
		filter: none;
		transition: filter 1s ease-in-out;
	}
/*Featured Wolf Border Option*/
	#main .featured-wolf a:first-of-type:before {
		z-index: 1;
		content: '';
		background-image: url('');
		filter: brightness(70%);
		background-size: 90% auto;
		background-repeat: no-repeat;
		display: inline-block;
		width: 200px;
		height: 700px;
		top: -3%;
		left: 7%;
		position: absolute;
		pointer-events: none;
	}

	@media (max-width: 768px) {
		#main .featured-wolf a:first-of-type:before {
			top: -142%;
			left: 26%;
			position: absolute;
		}
	}
/* Lead Wolf in Table*/ 
.table .row .card a img {
  border-radius: 5px 60px 5px 60px;
  border: 3px ridge #AD9052;
  filter: sepia(50%);
  width: 140px;
  height: 140px;
  transition: ease-in (0.1s);
}
.table .row .card a img:hover{
    box-shadow: 0 0 10px #AD9052;
   filter: none;
   transition: none;
}
/* Featured Wolf in Table */ 
.featured-wolf img {
  border-radius: 50px 5px 50px 5px;
  border: 3px ridge #AD9052;
  width: 140px;
  height: 120px;
  filter: sepia(50%);
}
.featured-wolf img:hover {
   box-shadow: 0 0 10px #AD9052;
   filter: none;
   transition: none;
}
.card-body .w-50:first-child div /* Border featured wolf in Sidebar */ {
    border: none !important;
}
.w-50 > a img /* Lead Wolf Icon Sidebar */ {
      border-radius: 50px 5px 50px 5px;
  border: 3px ridge #AD9052;
}
.w-50 div a img /* Featured Wolf Icon Sidebar */ {
      border-radius: 20px 5px 20px 5px;
  border: 3px ridge #AD9052;
}
/* Den Subheaders */
.table .subheader {
	background-color: rgba(188, 184, 159, 0.2);
	background: transparent;
}

/* PROFILE */
.table .left {
	background-color: rgba(50, 35, 21, 0.5);
	border-bottom: 1px solid #745131;
}

/* Odd Den Stripe */
.table-striped tbody tr:nth-of-type(odd) {
	background-color: rgba(50, 35, 22, 0.5);
}
/* Den Bottom */
.table td.bottom {
	background-color: rgba(18, 12, 8, 0.6);
	border-radius:0px 0px 5px 5px;
}
/* CAVE PUP/WOLF PROFILES */
.border,
.border-bottom,
.border-left,
.border-right,
.border-top {
	border: solid 3px #AD9052 !important;
	border-radius: 50px;
	margin: 5px;
	filter: sepia(50%);
}
.border:hover,
.border-bottom:hover,
.border-left:hover,
.border-right:hover,
.border-top:hover {
 border: solid 3px #AD9052 !important;
	border-radius: 100px;
	box-shadow: 0 0 5px #E8E0CE;
	margin: 5px;
	filter: none;
	transition: ease-in 0.8s;
}


.custom-control-label {
  color: #FCCE78;
  text-shadow: 2px 0px 2px #462E01;
  
}
/*Flower Divider */
hr.flowers {
	background: none;
	content: url('https://file.garden/aL4o-YAHXRIipaJF/image-from-rawpixel-id-6560350-png.png');
	height: 350px;
	width: 373px;
	margin-top: 5px !important;
	opacity: 0.6;
	filter: brightness(60%);
}
/* card view wolf name bar*/
.bg-dark {
  background-color: #42220F!important;
}
/* Nursing Puppy Badge*/
.badge-info {
    color: #191001;
    background-color: #FCCE78;
    border: 3px outset #FCCE78;
}
/*Make Card View Icons rounded*/
.rounded-bottom, .rounded-right {
    border-bottom-right-radius: 100px!important;
}

.rounded-bottom, .rounded-left {
    border-bottom-left-radius: 100px!important;
}

.rounded-bottom, .rounded-left {
    border-top-left-radius: 100px!important;
}

.rounded-bottom, .rounded-right {
    border-top-right-radius: 100px!important;
    border: 3px solid #B28051;
}
/* card box background !Change border in card body below!*/
.bg-light {
	background: rgba(21, 11, 5, 0.5) !important;
	box-shadow:0 0 3px #CBB990;
}
.text-light {
  color: #DCC4AC !important;
}
.card-header{
  background:rgba(193, 149, 108, 0.6);
  border-radius:5px;
  border: 3px double #85441E;
  color: #322315;
}
div.card-body.pt-1.pb-1 {
  Display: none;
}
tr {
	background: none;
	border: none;
	border-radius: 0;
}
#main .card{
  background: transparent !important;
  color: red !important;
  text-shadow: 0;
  border-radius:15px;
  border-collapse: separate;
  transition: .5s ease;
}
#main .card-body {
background-image: url('https://i.pinimg.com/736x/4c/2d/e1/4c2de1c5520df2651ec7686867af5792.jpg'); 
	background-size: 50%;
	background-repeat: repeat;
	background-position: center;
	box-shadow: 0 0 5px #000;
  color: #FCCE78 !important;
  text-shadow: 2px 0px 2px #462E01;
  border-radius:5px;
  border: 4px double #85441E;
  border-collapse: separate;
  transition: .5s;
	padding-left: 35px;
	font-weight: bolder;
	font-size: 18px;
}
/* DEN CARDS */
#denCards .card {
	background: none;
	border-radius: 5px;
	box-shadow:none;
	
}

#denCards .card-header {
	border-radius: 0 0 5px 5px;
	border: none;
	height: 35px;
	color: #D48023;
	background-color: #150B05;
}

img[src$="packdynasty.png"] {
	content: url('https://file.garden/aL4o-YAHXRIipaJF/3sDen1.png')!important;
	border-radius: 5px;
	opacity: 0.7;
	filter: sepia(60%)brightness(80%);
}
img[src$="packdynasty.png"]:hover {
  box-shadow: 0 0 10px #745131;
  filter: none;
}

img[src$="packoverview.png"] {
	content: url('https://file.garden/aL4o-YAHXRIipaJF/3sDen3.png')!important;
	border-radius: 5px;
	opacity: 0.7;
	filter: sepia(60%)brightness(80%);
	
}
img[src$="packoverview.png"]:hover {
box-shadow: 0 0 10px #745131;
  filter: none;
}

img[src$="breeding.png"] {
	content: url('https://file.garden/aL4o-YAHXRIipaJF/3sDen5.png')!important;
	border-radius: 5px;
	opacity: 0.7;
filter: sepia(60%)brightness(80%);
}
img[src$="breeding.png"]:hover {
box-shadow: 0 0 10px #745131;
  filter: none;
}  

img[src$="pupsitting.png"] {
	content: url('https://file.garden/aL4o-YAHXRIipaJF/3sDen2.png')!important;
	border-radius: 5px;
	opacity: 0.7;
	filter: sepia(60%)brightness(80%);
}
img[src$="pupsitting.png"]:hover {
  box-shadow: 0 0 10px #745131;
  filter: none;
}  


img[src$="nesting.png"] {
	content: url('https://file.garden/aL4o-YAHXRIipaJF/3sDen4.png')!important;
	border-radius: 5px;
	opacity: 0.7;
filter: sepia(60%)brightness(80%);
}
img[src$="nesting.png"]:hover {
   box-shadow: 0 0 10px #745131;
  filter: none;
}  

img[src$="socializing.png"] {
	content: url('https://file.garden/aL4o-YAHXRIipaJF/3sDen6.png')!important;
	border-radius: 5px;
	opacity: 0.7;
}
img[src$="socializing.png"]:hover {
 box-shadow: 0 0 10px #745131;
  filter: none;
}  

img[alt="Pack Dynasty"] + .card-header b {
	font-size: 0;
}

img[alt="Pack Dynasty"] + .card-header b::before {
	content: "PACK DYNASTY" !important;
	white-space: pre-wrap;
	font-size: 20px;
	text-align: center;
	display: inline-block;
	width: 100%;
	letter-spacing: 2px;
	font-family: 'Fondamento';
		color: #745131;
}

img[alt="Pack Overview"] + .card-header b {
	font-size: 0;
}

img[alt="Pack Overview"] + .card-header b::before {
	content: "PACK OVERVIEW" !important;
	white-space: pre-wrap;
	font-size: 20px;
	text-align: center;
	display: inline-block;
	width: 100%;
	letter-spacing: 2px;
		font-family: 'Fondamento';
		color: #745131;
}

img[alt="Breeding"] + .card-header b {
	font-size: 0;
}

img[alt="Breeding"] + .card-header b::before {
	content: "BREEDING" !important;
	white-space: pre-wrap;
		font-size: 20px;
	text-align: center;
	display: inline-block;
	width: 100%;
	letter-spacing: 2px;
			font-family: 'Fondamento';
		color: #745131;
}

img[alt="Pupsitting"] + .card-header b {
	font-size: 0;
}

img[alt="Pupsitting"] + .card-header b::before {
	content: "PUPSITTING" !important;
	white-space: pre-wrap;
		font-size: 20px;
	text-align: center;
	display: inline-block;
	width: 100%;
	letter-spacing: 2px;
			font-family: 'Fondamento';
		color: #745131;
}

img[alt="Nesting"] + .card-header b {
	font-size: 0;
}

img[alt="Nesting"] + .card-header b::before {
	content: "NESTING" !important;
	white-space: pre-wrap;
		font-size: 20px;
	text-align: center;
	display: inline-block;
	width: 100%;
	letter-spacing: 2px;
			font-family: 'Fondamento';
		color: #745131;
}

img[alt="Socializing"] + .card-header b {
	font-size: 0;
}

img[alt="Socializing"] + .card-header b::before {
	content: "SOCIALIZING" !important;
	white-space: pre-wrap;
	font-size: 20px;
	text-align: center;
	display: inline-block;
	width: 100%;
	letter-spacing: 2px;
		font-family: 'Fondamento';
		color: #745131;
}

/* Progress Behind Stat Bars */
.progress {
	background: rgba(116, 81, 49, 0.3) !important;
	border-radius:5px;
}

/* userlog*/
.dropdown-menu.show,.dropdown-item {
    background-color: #42220F;
}.dropdown-item:hover {
    background-color: #745131;
}
.dropdown-divider {
    border: none;
}

/* Stat Bars */
.bg-warning, #main .bg-success  {
	background-color: #CBB890 !important;
	border-radius:5px;
}
#sidebar .bg-danger, .bg-primary {
	background-color: #BCA471 !important;
	border-radius:5px;
}
#sidebar .bg-info, #main .bg-danger {
	background-color: #AD9052 !important;
	border-radius:5px;
}
#sidebar .bg-success, #main .bg-info {
	background-color: #8E7643 !important;
	border-radius:5px;
}

.s-chat-sidebar .fa-lg,.fa-minus:before{
  color: black!important;
}

#chatMessagePinned.s-chat-message__pinned {
	background-color: #322315;
	color: #C1956C;
	border: none;
	padding: 5px;
	font-family: 'Fondamento';
	font-size: 15px;
}
.s-chat-message:nth-child(odd) {
	background: rgba(116, 81, 49, 0.6);
	color: #EADBCD!important;
font-family: 'Fondamento';
	font-size: 12px;
}
.s-chat-message:nth-child(even) {
	background: rgba(147, 103, 62, 0.6);
	color: #EADBCD!important;
	font-family: 'Fondamento';
	font-size: 12px;
}
.s-chat-sidebar #label_currentChannel,#fra_chatContainer #txtChatInput,.s-chat-sidebar #fraChatChannelMenu{
  background-color: rgba(147, 103, 62, 0.6);
  color: #120D08!important;
	border: none;
	padding: 5px;
}
/*0/150*/ 
#txtChatContainer #lblCharacterCounter { color: #504426;
/* Code of Conduct*/
} #txtChatContainer a { color: #AD9352;
text-shadow: none;}

textarea.form-control, textarea.form-control:focus{
  border-radius:5px;
  background-color: rgba(193, 149, 108, 0.4);
  color: #120D08!important;
	border: none;
	box-shadow: 0 0 5px #000;
}
select.form-control, select.form-control:focus {
   border-radius:5px;
  background-color: rgba(193, 149, 108, 0.4);
  color: #120D08!important;
	border: 2px ridge #322315;
  
}
input.form-control, input.form-control:focus{
  border-radius:5px;
  background-color: rgba(193, 149, 108, 0.4);
  color: #120D08!important;
	border: none;
	border: 2px ridge #322315;
}
.bg-bar-input{
  background-color: #745131;
  color: #120D08!important;
	border: none;
	border-radius:5px;
}
	
.btn,.btn.btn-htmlinput{
	background-color: rgba(193, 149, 108, 0.6);
  color: #120D08!important;
	border: 3px outset #322315;  
	border-radius:5px;
	font-size: 15px;
}
.btn:hover,.btn.btn-htmlinput:hover{
	background-color: rgba(220, 196, 172, 0.8);
  color: #533B23!important;
	border: none;  
	transition-duration: .5s;

}
/* Keep Scrollin', Scrollin', Scrollin' */
::-webkit-scrollbar {
  background:#120D08;
	width: 10px;
}
::-webkit-scrollbar-thumb {
  background: #322315;
  border-radius:5px;
}
/* Boxes */
.boxcontainer {
	background: none;
	height: auto;
	padding: 0px;
	display: flex;
	justify-content: center
}

/*H Box1 Large*/
.Box1 {
	float: left;
  background: rgba(18, 20, 5, 0.6);
	box-shadow: 0 0 3px #394411;
  color: rgba(55, 85, 70, 1);
	padding: 0px;
	border: none !important;
	margin: 5px;
	height: 55px;
	width: 92%;
	overflow: hidden;
	transition: height 1s;
	padding: 15px;
	text-align: center;
	border-radius:5px;
}
.Box1:hover {
	overflow-x: hidden;
	overflow-y: auto;
	height: 180px;
}

/*H Box2 Medium*/
.Box2 {
	float: left;
   background: rgba(18, 20, 5, 0.6);
	box-shadow: 0 0 3px #394411;
  color: rgba(55, 85, 70, 1);
	padding: 0px;
	border: none !important;
	margin: 5px;
	height: 55px;
	width: 42%;
	overflow: hidden;
	transition: height 1s;
	padding: 15px;
	text-align: center;
	border-radius:5px;
}
.Box2:hover {
	overflow-x: hidden;
	overflow-y: auto;
	height: 180px;
}

/*H Box3 Small */
.Box3 {
	float: left;
  background: rgba(18, 20, 5, 0.6);
	box-shadow: 0 0 3px #394411;
  color: rgba(55, 85, 70, 1);
	padding: 0px;
	border: none !important;
	margin: 5px;
	height: 55px;
	width: 24%;
	overflow: hidden;
	transition: height 1s;
	padding: 15px;
	text-align: center;
	border-radius:5px;
}
.Box3:hover {
	overflow-x: hidden;
	overflow-y: auto;
	height: 180px;
}

/*S Box4 Small */
.Box4 {
	float: left;
  background: rgba(18, 20, 5, 0.6);
	box-shadow: 0 0 3px #394411;
  color: rgba(55, 85, 70, 1);
	padding: 0px;
	border: none !important;
	margin: 5px;
	height: 180px;
	width: 24%;
	overflow: auto;
	padding: 15px;
	text-align: center;
	border-radius:5px;
}

/*S Box5 Medium*/
.Box5 {
	float: left;
  background: rgba(18, 20, 5, 0.8);
	box-shadow: 0 0 3px #394411;
  color: #D8DDE9;
	padding: 0px;
	border: none !important;
	margin: 5px;
	height: 180px;
	width: 42%;
	overflow: hidden;
	padding: 15px;
	text-align: center;
	border-radius:5px;
}
.Box5:hover {
	overflow-x: hidden;
	overflow-y: auto;
	height: 180px;
}

/*S Box6 Large*/
.Box6 {
	float: left;
 background: rgba(18, 20, 5, 0.8);
	box-shadow: 0 0 3px #394411;
  color: #D8DDE9;
	padding: 0px;
	border: none !important;
	margin: 5px;
	height: 180px;
	width: 92%;
	overflow: hidden;
	padding: 15px;
	text-align: center;
	border-radius:5px;
}
.Box6:hover {
	overflow-x: hidden;
	overflow-y: auto;
	height: 180px;
}

#footer {
  background: transparent;
}
