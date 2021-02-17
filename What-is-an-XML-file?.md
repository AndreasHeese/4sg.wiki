_Most people on GitHub will know this, but 4sg is also a tool for people who don't care about programming._

An XML file is a text file that can be edited with any editor, such as HTML files, too. The structure is given to the text by assignment to elements that are enclosed in angle brackets (`<` and `>`) like in HTML, but these elements aren't specified. They can be defined freely. Every element consists of two tags, one opening an one closing the element and including a slash at the beginning like `</`. Everything in angle brackets is structure definition, everything else is content. Wait, the structure definition names are also kind of content. And attributes are inside the angle brackets and data, too. Short, similar data and metadata can be defined as attributes of the elements to get a clearer structure.

Example, not related to 4sg structure:

    <root>
        <element>data of first element</element>
        <element attribute="data of attribute">data of second element</element>
    </root>

Elements can contain data, other elements or nothing at all. In the latter case, they can be written either `<element></element>` or `<element />` being closed instantly. Attributes are also contained, but they are located inside the opening tag.

The data to be displayed in the generated diagram is delivered in a XML file, and the user is the one to prepare it. The easiest attempt is to adapt an existing example.

Once the XML file for your diagram is completed, updating the values is easy. You literally only change the values of the defined flows and everything gets adjusted with generating the SVG file. Displaying next year's figures with a nice graphic becomes a no brainer.