# Crawler
Wrote Twittercrawler to fetch ca. 1000 tweets from specific twitteraccounts. Currently it can fetch up to 7 authors per run. After each run a 5 Minute break is required. [Edit 2018/1/14: Added Sleep Function. Specified Twitteraccounts will be crawled automatically. With current Version, 20 authors / >20,000 tweets can be crawled without pause. Also: Only original tweets are saved. Retweets etc. will be filtered, although unfortunately this happens locally, meaning all tweets are crawled and only then filtered. (However, all statistics listed define tweets as filtered tweets.) Tweets are now in full length available!]
[Deprecated: At the moment the runs have to be manually initiated (no sleep timer yet). Also long tweets will be shortened automatically. Trying to remove that]

## How To configure
* No configuration out of the box needed
* To change authors:
  * Twitterhandle of authors required (e.g. @realDonaldTrump --> "realDonaldTrump")
  * [Edit only array _user _is needed] [Deprecated: in main method: look what array is given to crawlTweets]
  * Include authors in array 
  * Your Data will be saved in folder src/main/resource/_Domain_/_Twitterhandle_

# Data
The Data will be saved in the following folder src/main/resource/_Domain_/_Twitterhandle_/_NumOfTweet_. Each tweet will be saved as .txt file. In it there should be a JSON representation of a twitter4j Status Object. It contains the tweets text, author name and other meta data. Could probably be smaller, since there is also some data of the Twitteraccount used to crawl the tweets in it as well as probably useless metadata. To improve perfomance, maybe there is some optimization potential. Also on Domainlevel there will be a Statistics.txt file for the crawl(still some bugs and mistakes).

# Performance and Data Volume

Excerpt from Statistics.txt:
Statistics for Crawl on: 
Mi Jan 31 21:09:59 MEZ 2018
---------------------------------
* General:
* Number of accounts crawled:                     100
* Number of domains:                                5
* Number Of female users:                          22
* Number Of male users:                            78
* Number of tweets crawled:                   104,372
* Number of chars crawled:                 10,192,145



List of Accounts:
* Domain     Country    Name            TwitterHandle
* Sports	US	LeBron James	KingJames
* Sports	US	Kevin Durant	KDTrey5
* Sports	US	SHAQ	SHAQ
* Sports	US	Kobe Bryant	kobebryant
* Sports	US	Stephen Curry	StephenCurry30
* Sports	US	John Cena	JohnCena
* Sports	US	Serena Williams	serenawilliams
* Sports	US	Carmelo Anthony	carmeloanthony
* Sports	US	Floyd Mayweather	Floydmayweather
* Sports	US	Chris Paul	CP3
* Sports	US	Dwight Howard	DwightHoward
* Sports	US	Triple H	TripleH
* Sports	US	Tiger Woods	TigerWoods
* Sports	US	Randy Orton	RandyOrton
* Sports	US	Mike Tyson	MikeTyson
* Sports	US	DWade	DwyaneWade
* Sports	UK	Wayne Rooney	WayneRooney
* Sports	UK	Gareth Bale	GarethBale11
* Sports	UK	Rio Ferdinand	rioferdy5
* Sports	UK	Gary Lineker	GaryLineker
* Sports	UK	Lewis Hamilton	LewisHamilton
* Sports	UK	Gary Neville	GNev2
* Sports	UK	Michael Owen	themichaelowen
* Sports	UK	Andy Murray	andy_murray
* Sports	UK	Joey Barton	Joey7Barton
* Sports	UK	Jack Wilshere	JackWilshere
* Sports	UK	Jenson Button	JensonButton
* Sports	UK	Joey Barton	Joey7Barton
* Sports	UK	Tom Daley	TomDaley1994
* Politics	US	Barack Obama	BarackObama
* Politics	US	Donald Trump	realDonaldTrump
* Politics	US	Hillary Clinton	HillaryClinton
* Politics	US	Bill Clinton	BillClinton
* Politics	US	Bernie Sanders	SenSanders
* Politics	US	Mike Pence	mike_pence
* Politics	US	Elizabeth Warren	SenWarren
* Politics	US	Cory Booker	SenBooker
* Politics	US	Marco Rubio	marcorubio
* Politics	US	Paul Ryan	SpeakerRyan
* Politics	US	John Kerry	JohnKerry
* Politics	US	Al Gore	algore
* Politics	US	Ted Cruz	tedcruz
* Politics	US	John McCain	SenJohnMcCain
* Politics	UK	David Cameron	David_Cameron
* Politics	UK	Jeremy Corbyn	jeremycorbyn
* Politics	UK	Nigel Farage	Nigel_Farage
* Politics	UK	Sadiq Khan	SadiqKhan
* Politics	UK	Nicola Sturgeon	NicolaSturgeon
* Politics	UK	Ed Miliband	Ed_Miliband
* Politics	UK	Theresa May	theresa_may
* Politics	UK	Shama Junejo	ShamaJunejo
* Politics	UK	Nick Clegg	nick_clegg
* Politics	UK	William Hague	WilliamJHague
* Politics	UK	Alex Salmond	AlexSalmond
* Politics	UK	Tim Farron	timfarron
* Politics	UK	Caroline Lucas	CarolineLucas
* Politics	UK	John Prescott	johnprescott
* Actor	US	Jimmy Fallon	jimmyfallon
* Actor	US	Kevin Hart	KevinHart4real
* Actor	US	Neil Patrick Harris	ActuallyNPH
* Actor	US	Daniel Tosh	danieltosh
* Actor	US	Leonardo DiCaprio	LeoDiCaprio
* Actor	US	Ashton Kutcher	aplusk
* Actor	US	Jim Carrey	JimCarrey
* Actor	US	Stephen Colbert	StephenAtHome
* Actor	US	Zac Efron	ZacEfron
* Actor	US	Cameron Dallas	camerondallas
* Actor	US	Tom Hanks	tomhanks
* Actor	US	Seth McFarlene	SethMacFarlane
* Actor	US	Ashley Tisdale	ashleytisdale
* Actor	US	Dwayne Johnson	TheRock
* Actor	US	Sarah Silverman	SarahKSilverman
* Actor	US	Zendaya	Zendaya
* Actor	UK	Emma Watson	EmmaWatson
* Actor	UK	Ricky Gervais	rickygervais
* Actor	UK	James Corden	JKCorden
* Actor	UK	Jimmy Carr	jimmycarr
* Actor	UK	Pegg News	simonpegg
* Actor	UK	Jack Whitehall	jackwhitehall
* Actor	UK	John Cleese	JohnCleese
* Actor	UK	Alan Carr	AlanCarr
* Actor	UK	Eddie Izzard	eddieizzard
* Actor	UK	Ian McKellen	IanMcKellen
* Actor	UK	Michelle Keegan	michkeegan
* Actor	UK	John Bishop	JohnBishop100
* Actor	UK	Tom Hiddleston	twhiddleston
* Actor	UK	Stephen Fry	stephenfry
* Actor	UK	Tom Felton	TomFelton
* Actor	UK	Joseph Morgan	JosephMorgan
* Broadcast Star	US	Ellen DeGeneres	TheEllenShow
* Broadcast Star	US	Kim Kardashian West	KimKardashian
* Broadcast Star	US	Oprah Winfrey	Oprah
* Broadcast Star	US	Kendall Jenner	KendallJenner
* Broadcast Star	US	Rachel Maddow	maddow
* Broadcast Star	US	Jessica Simpson	JessicaSimpson
* Broadcast Star	US	Nash Grier	Nashgrier
* Broadcast Star	US	Andrea Russett	AndreaRussett
* Broadcast Star	US	Nicole Polizzi	snooki
* Broadcast Star	US	Bethany Mota	BethanyMota
* Broadcast Star	US	Michael Wilbon	RealMikeWilbon
* Broadcast Star	US	Rachael ray	rachaelray
* Broadcast Star	US	Alton Brown	altonbrown
* Broadcast Star	US	Joey Graceffa	JoeyGraceffa
* Broadcast Star	UK	Jonathan Ross	wossy
* Broadcast Star	UK	John Oliver	iamjohnoliver
* Broadcast Star	UK	Phillip Schofield	Schofe
* Broadcast Star	UK	Marcus Butler	MarcusButler
* Broadcast Star	UK	Charlotte Crosby	Charlottegshore
* Broadcast Star	UK	Richard Hammond	RichardHammond
* Broadcast Star	UK	Mark Wright	MarkWright_
* Broadcast Star	UK	Vicky Pattison	VickyPattison
* Broadcast Star	UK	Reham Khan	RehamKhan1
* Broadcast Star	UK	Holly Hagan	HollyGShore
* Broadcast Star	UK	Gino D'Acampo	Ginofantastico
* Broadcast Star	UK	Emma Willis	EmmaWillis
* FunMix	US	Elon Musk	elonmusk
* FunMix	US	Freddie Wong	fwong
* FunMix	US	Justin Bieber	justinbieber
* FunMix	US	Lord Voldemort	Lord_Voldemort7
* FunMix	US	Big Ben	big_ben_clock
* FunMix	US	NASA	NASA
* FunMix	US	The Onion	TheOnion
* FunMix	US	Wendy's	Wendys
* FunMix	US	Arnold Schwarzenegger	Schwarzenegger
* FunMix	US	Bill Gates	BillGates
* FunMix	US	Bill Nye	BillNye
* FunMix	US	Dalai Lama	DalaiLama
* FunMix	US	Papst Franziskus	Pontifex


