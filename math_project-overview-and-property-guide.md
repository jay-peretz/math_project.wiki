The project uses angularjs to build out the page in the browser.  The flow of code is something like this:

1) The file index371.html (or index372.html) is the initial page.  This page engages angularjs through "angular.bootstrap(document, ['mathSkills','mathSkills.services']);" in the file loader code and "div ng-view" in the page html.

2) The angularjs code looks for an angular module called 'mathSkills', which it finds in the "js" folder in the 'mathSkills.js' file.  The file 'mathSkills.services' is injected into the mathSkills module here, and the other services are defined with respect to 'mathSkills.services' ('mathSkills.services.js' is empty, but necessary to angularjs). 

3) Inside 'mathSkills.js', the '$routeProvider' angular service looks at the current URL, and fills in the index page 'div' having attribute 'ng-view' with the appropriate partial html, which is connected to the code in the appropriate controller.  For example, if the URL shows '/' after 'index371.html#', the partial 'partials/controllers/home.html' is inserted into the div having attribute 'ng-view', and the logic in 'js/controllers/home.js' is brought into play.  

4) According to the "when" properties defined on $routeProvider in mathSkills.js, additional partial html is brought into the index page (in the 'div' having attribute 'ng-view') and the controller code for that portion of the page is assigned.  The logic in 'problem-set-list.js' brings in the courseData service and supplies a problem set, which the logic in 'problem.js' assigns to $scope.mainAnswer and $scope.workbook (these become attributes of the ms-problem' tag in 'problem.html').  <em>Note that the partial 'problem.html' utilizes the tag 'ms-problem' (there's no 'problem' tag)</em>; the 'ms-problem' tag is controlled by the logic of the 'ms-problem.js' directive.  This is where the page begins to fill itself out beyond the partials provided by $routeProvider, based on partials and directives that begin with the 'ms-problem' tag and the ms-problem directive. 

5) The 'ms-problem.js' directive puts the html in 'ms-problem.html' to the page.  The 'ms-problem.html' contains the tabs for the solution panel and the workbook panels, as well as the 'ms-panel-group' tags that pick up the {{mainAnswer}} and {{workbook}} attributes (referenced in the panelgroup attribute of the 'ms-panel-group' tag).  

6) The 'ms-panel-group.js' directive controls which problem or workbook panel is displayed (using the '\ms-panel' tag in the partial 'ms-panel-group.html').  The 'ms-panel-group.js' directive also controls the response to the 'panelDone' event (including the closing of the modal in the modal tag on the index page), along with the broadcast of the 'answerBtn' event to ms-panel.js (which broadcasts a 'setAnswerBtn' event to ms-controls.js) and some of the focus and help event logic. (As of 20Jun2014, a property 'provideFeedback:true'  (use no quotes) can be added in addition to the 'problem', 'answer', and 'controls' properties in a template, and if that template is the template used in the last problem of the problem set, a feedback page will be displayed after the last problem is completed-- the logic for this is in problem.js.)

***6a) A problem data object property 'answerBtn': 'noAnswer' inhibits the display of the "check answer" button outside of the help display, and changes the label of the 'check answer' button to 'next' in the help display (or to the value supplied), for all the panels of a problem.  See problem 1.3 for an example.  The 'answerBtn' property's behavior can be overridden for a particular step with the "stepwiseNextProblem" property (see 6c).

***6b) The modal display is set by the addition of both a 'modalButton' property and a 'modalText' property on the controls section of the problem data template.  The 'modalButton' property contains the modal button label text, and the 'modalText' property contains whatever is to be displayed when the button is clicked. See problem 23.1 for an example.  A third property 'modalClass' can be added with a value of 'modalMiddleLeft' to move the modal display to the middle left of the screen (effective 5/13/14); see problem 25.1 for an example.

***6c) A property of "stepwiseNextProblem": true in the controls section of problem data changes the label of the "check answer" button in the last workbook step to "next problem" (example 20.3).  If the properties "checkAnswer":true and "stepwiseNextProblem": "Check Answer" are both present in the controls section, the answerBtn: 'noAnswer" property in the problem data is overridden for this step only so that a "Check Answer" button will appear (example j.1).

7) the 'ms-panel.js' directive brings in the 'ms-panel.html' partial, and here we see the layout typical of the math project, with an 'ms-expression' tag receiving the problem portion of the problem data, another 'ms-expression' tag receiving the answer portion, and a 'ms-controls' tag for the controls on the right-hand side of the page.  Likewise there is an 'ms-expression' tag for the help-panel span, and an ms-controls tag for the help panel.  

***7a) The function 'fixBottomRight' that is called from 'ms-panel.html' in the 'ms-controls' tag is in ms-controls.js, and looks for a property 'fixBottomRight':true that can be supplied on the 'controls' section of the problem data template (if true, the controls are moved to the bottom-right hand corner of the screen).  See problems g.3 or h.3 for an example.  A property of "fixBottomRight": "hidden" removes the controls display completely from the panel where the property is applied (see the "diagnostic.js" problem set in data372 for an example).

***7b) The variable "fixHelpClass" in the help panel "ms-controls" tag in 'ms-panel.html' is for css classes set by ms-controls.js, which looks for a property "fixHelpControls": true that can be supplied on the 'controls' section of the problem data template (if true, the controls in the help panel are fixed in position so that they remain on the screen as the help panel is scrolled).  See problem 22.2 for an example.

8) The 'ms-expression.js' directive receives the problem data (via the 'data-utils.js', 'directive.utils.js', 'problem-data.js', and 'parser.js' services) and puts the manipulated and parsed 'expected' value to the page.  The services include functions that can:

***8a) shuffle the problem data set problem order (shuffleArraySections() in 'data-utils.js', example problem set 16.4);

***8b) pre-process strings written in the math_project language that appear in the problem set problem data so that they only require the usual 2 instead of 4 backslashes (pre() in 'data-utils.js', example problem set 11.1);

***8c) flip the variables in subsequent problem steps according to the answer given in a previous problem step (flip() in 'problem-data.js', example problem set 16.4 or 21.2 which uses ms-data-set, directive tag \\\set- more info see 10c, below);

9) The service 'ms-parser.js' translates strings of terms in the math_project language, each term consisting of a double back-slash followed by a tag name followed by parameters in curly braces, into values on the scope that are entered in the templates provided by the directives that define the tag name to the parser.

10) Also of note:

***10a) The 'ms-wb.js' directive has the option to include 'end' as a parameter, in which case a correct answer in the material in the first parameter of the 'wb' tag will result in a "panelDone" event, regardless of ensuing problem or workbook steps (see example problem 16.4).  An exception to this would be the enclosure of a set of buttons inside a 'btngrp' tag (see 10i).

***10b) The 'ms-choose.js' directive allows a correct or incorrect answer in the prior workbook step to determine one of two possible strings in the math-project language to be displayed in this workbook step (see example problem 16.4).

***10c) The 'input.js' and 'fraction.js' directives are set up to allow the tags to include an array of multiple possible answers separated by commas as the parameter.  If multiple inputs are present, the answers from the same position in the array of each input are corresponded in determining a true or false response to "check answer".  This mechanism is used, for example, in the step prior to the workbook steps that employ flip (as in the fractions with 'select' tags, problem 16.4). The 'input.js' directive also accepts an answer of \&#00; which causes the input box to accept no answer as correct, but any other answer as wrong (see problems 15-16, 19-20 in DD.1).

***10d) The 'pan.js' directive allows for a 'pan' tag to be added, the first two parameters of which represent the number of bootstrap spans for the problem and answer sections of the panel display (respectively), and the last parameter of which contains the string in the math_project language representing the contents of the problem or answer section where the 'pan' tag is employed.  Pan affects both the problem and answer sections, even though it's only added to one or the other (for example in problems 10.5 and 23.1).  

***10e) The "enlarge-operator.js" filter is employed in ms-string.js and ms-fraction.js to convert and enlarge operators that may appear in these tags (operator text symbols converted are:  *, =, +, -); see example in problem set 372 b.1 help.  The enlarge-ops.js filter also will convert a / to ÷ and enlarge it provide the forward slash is not followed by a letter; it will enlarge a period if the period is followed by a number; and it will enlarge left and right parenthesis provided the parenthesis is the only character in the string tag (see n.1).  

***10f) The angular.js file in lib/angular was modified 18 April 2014 at line 14636 from ".text(option.label);" to ".html(option.label);", to enable exponents as superscript in a select box (using html such as:  sup2;).  

***10g) The "\\image" tag adds the path in its first parameter to "img/math_project_images/", and creates an <img> element that is put to the page.  Optional second "alt", third "width", and fourth "height" parameters can be included as of 20Jun2014 (the width and height are added both as attributes and as an inline style override).

***10h) The "\\fracstr" tag will not add commas to numbers over 999 (unlike the "\\str" tag).  The tag suffixes non-breaking spaces to negative numbers so that when the "size" function computes the size of numerator and denominator, the numbers in the numerator are centered over the numbers in the denominator.  The \\fracstr tag should only be used for the numerator and denominators of fractions (not the whole number part) due to this addition of space behind negative numbers.

***10i) The 'btngrp' tag prevents a 'panelDone' event when a button is clicked.  Clicking on a button inside a 'btngrp' colors the button according to correct or incorrect, but the panel does not advance without a click on 'check answer'.

All directives, services, and filters must be represented in both index files, and are loaded by an angular loader taken from the online angular tutorial.  All css files are imported in app.css in the css file.  All problem data files are represented in three places in the app/js/services course-data.js (371) and course-data2.js (372) files, as well as in the appropriate index file.

CSS that overrides Bootstrap classes is in app.css.

That's a cursory overview of how the project works, and some of the tools that have been arrived at to allow particular problem displays and problem threads in the project.

