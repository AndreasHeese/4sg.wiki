### Problems

Problems can arise, if the program used to display the generated SVG file does not adequately support the SVG standard. Already named is the problem with Adobe Illustrator, whose implementation of the Bezier curves is incorrect. These problems do not occur when displaying in the browser. Older browsers like IE or Edge pre version 79 (after switching to the Chromium Blink Rendering Engine the error has been resolved) do not support the SVG property `dominant-baseline=""` for text. 4sg uses this attribute to position texts vertically. With IE or Edge, therefore texts are incorrectly centered.

A great advantage of SVG graphics is that they can be further processed. When integrating in the generation of PDF files via XSL-FO using the Antenna House software gradients are not processed. In this case it is useful to define a colour for the `<flow>`, so that a single-colour surface is created that will be processed without problems. The script can be integrated into the XSL-FO process so that the graphics instantly can be created with the PDF file and without any further step.

The implementation of the SVG standard itself also contains errors. If a Bezier curve is defined as a straight line, a colour gradient is also not displayed. The script therefore distinguishes between straight and other flows. A `<flow>` is normally represented as a Bezier curve `<path>` in the SVG File. Is it a straight one, a `<rect>` rectangle is generated. In the displayed grafic no difference is visible, only the generated source code of the SVG file differs.

### Limitations

The rectangle boxes can contain text that is not only aligned left (start), middle or right (end), but also vertical with top, middle and bottom. For the curved flow lines, only horizontal alignment is possible. The reason is, that offsetting bezier curves isn't trivial, as shown in [A Primer on Bézier Curves](https://pomax.github.io/bezierinfo/#offsetting). In fact the 4sg code is quite short because it doesn't hassle with this problem and lets SVG do the work by defining every flow with just one curve and setting the stroke width to the value equivalent (that is the value x some factor for comparable heights of different diagrams). For text following the flow there is that one curve. Offsetting the curve would be too much effort for the simple script and moving the curve up or down would not display in a satisfying way.

On the other hand, because flow text always runs on a path, the vertical alignment can also be defined with percentage values. These values combine with the start/middle/end alignment, so `startOffset="25"` can be a text starting, ending or being centered at 25% of the flow. Centered text at 50% is the default setting. This isn't possible with text in boxes, but for flows it comes in handy, because they can intersect.

Flows only flowing from left to right is also a limitation. This might be easier to solve but would also bloat the code.

### Hints

An automatic display of proportional percentages of the recorded values is not available. Different amounts can result in different stacks, so the total value to be calculated as 100% cannot be determined automatically. If percentages are to be displayed, the corresponding percentage values instead of the absolute values should be inserted into the XML file. The percent symbol is to be used as a unit attribute, for example in the root element: `<root unit="%">`.

The default values of the attributes are stored in the script in the defaults variable. There designations sometimes differ from the names of the attributes because for different use cases different values are stored.

If questions arise or problems occur, please use this repository's discussions or raise an issue.