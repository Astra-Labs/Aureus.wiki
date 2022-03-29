You can find all of Aureus' pre-made typographic styles as text widgets. Each typography style has a TextStyle (that sizes & changes the font weight according to user accessibility settings) and a Text widget. 

You can change the color of text using the decorationPriority parameter. decorationPriority.standard shows the appropriate contrast for the current mode (light vs. dark). decorationPriority.important shows the SAME color as the current mode for important contrasting items. 

#### Usage 
~~~

Text text1 = HeadingOneText('Heading One', decorationPriority.standard);
TextStyle heading1Style = heading1(); 

Text text2 = HeadingTwoText('Heading Two', decorationPriority.standard);
TextStyle heading2Style = heading2(); 

Text text3 = HeadingThreeText('Heading Three', decorationPriority.standard);
TextStyle heading3Style = heading3(); 

Text text4 = HeadingFourText('Heading Four', decorationPriority.standard);
TextStyle heading4Style = heading4(); 

Text text5 = SubheaderText('Subheader', decorationPriority.standard);
TextStyle subheadingStyle = subheading(); 

Text text6 = BodyOneText('Body One', decorationPriority.standard);
TextStyle body1Style = body1(); 

Text text7 = BodyTwoText('Body Two', decorationPriority.standard);
TextStyle body2Style = body2(); 

Text text8 = ButtonOneText('Button One', decorationPriority.standard);
TextStyle button1Style = button1(); 

Text text9 = ButtonTwoText('Button Two', decorationPriority.standard);
TextStyle button2Style = button2(); 

Text text10 = TagOneText('Tag One', decorationPriority.standard);
TextStyle tag1Style = tag1(); 

Text text11 = TagTwoText('Tag Two', decorationPriority.standard);
TextStyle tag2Style = tag2(); 

~~~