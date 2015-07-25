Welcome to the first issue of the Sensory Aesthetics fanzine. This zine is about creating dialogue around the future of computing and humanity. It is printed in small run editions (you are holding n/200. Sensory Aesthetics was conceived of as a generative fanzine by James Tichenor (@jamestichenor) and Joshua Walton (@brunchstorm), two interaction designers with a love for how computing can extend and augment human understanding and capability. We hope you enjoy the zine and please come find us or contact us @sensoryixd with questions or comments. 

Making your own zine:
Edit zine.xml and add your own content or make a program than can output the xml content.

    <?xml version="1.0"?>
    <zine>
    <cover id="1">
	<page id="2">
		<heading>Hello World</heading>
	</page>
	<page id="1">
		<heading>Sensory Aesthetics</heading>
		<subheading>A generative fanzine about the future of Computing.</subheading>
		<footer>Issue 001: Compiled and rendered for Foocamp 2015 (n/200)</footer>
	</page>
    </cover>
    <spread id="1">
	<page id="1">
	   <heading></heading>
	   <subheading></subheading>
	   <body></body>
        </page>
        <page id="2">
	   <heading></heading>
	   <subheading></subheading>
	   <body></body>
        </page>  
    </spread>
    </zine>

TODO List for issue one:
- [ ] Fix leading on cover / make fit on one line
- [ ] Create cover generative images
- [X] Move inner margin in
- [ ] Erase parenthesis from page 1
- [ ] Make 'corkscrew treatment' for zine
- [ ] Add space before last line of footer for page 4
- [ ] Do some bg graphics that cross the spreads for pete's sake
- [ ] Fix image sizes
- [ ] Fix Spacemind image
- [ ] Add Felix Hess photo
- [ ] Personal / Communal Mural Art
- [X] Make top margin smaller and bottom margin larger

Writing / Editing Work:
- [x] Edit code page content
- [ ] Work on writing for 'Trending towards Empath'
- [ ] Personal and Communal Computing
- [x] Kill the rectangles
- [ ] Documentation of XML format 

TODO List for zine engine:
- [ ] Make string replacement tool with variable that can replace with generative text
- [ ] Make body text larger
- [ ] Make image placement use blend DARKEN to eliminate backgrounds