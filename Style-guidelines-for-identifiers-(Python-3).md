### Style guidelines for identifiers

<span class="good-practice">A <span class="good-practice-term">good
practice</span> when naming variables is to use all lowercase letters
and to place underscores between words.</span> This lowercase and
underscore convention for naming variables originates from the Python
style guide, <a
href="http://www.python.org/dev/peps/pep-0008/#descriptive-naming-styles"
target="_blank">PEP 8</a>. <span class="term" obeycase="true">PEP
8</span> (PEP is an acronym for Python Enhancement Proposal) is a
document that outlines the basics of how to write Python code neatly and
consistently. Code is read more often than written, so having a
consistent variable naming scheme helps to ensure that programmers can
understand each other's code.

Programmers should create meaningful names that describe an item's
purpose. If a variable will store a person's age, then a name like "age"
is better than "a". <span class="good-practice">A <span
class="good-practice-term">good practice</span> when dealing with
scientific or engineering names is to append the unit of measure, for
example, instead of temperature, use temperature_celsius.</span>
Abbreviations should only be used if widely understandable, as in
tv_model or ios_app. While meaningful names are important, very long
variable names, such as "average_age_of_a\_UCLA_graduate_student," can
make subsequent statements too long and thus hard to read, so
programmers find a balance between meaningful names and short names.
Below are some examples of names that perhaps are less meaningful and
more meaningful.

Table 2.2.1: Use meaningful variable names.

| Purpose                                                      | Less meaningful names                                          | More meaningful names                                                         |
| ------------------------------------------------------------ | -------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| The number of students attending UCLA                        | <code>ucla</code><br /><code>num</code><br /><code>nu</code>   | <code>num_students_ucla</code><br /><code>qty_ucla_student_body_pop</code>    |
| The size of a television set measured as its diagonal length | <code>sz_tv</code><br /><code>size</code>                      | <code>diagonal_tv_size_inches</code>                                          |
| The word for the ratio of a circle's circumference/diameter  | <code>p</code>                                                 | <code>pi</code>                                                               |
| The number of jelly beans in a jar, as guessed by a user     | <code>guess</code><br /><code>num</code><br /><code>njb</code> | <code>num_guessed_jelly_beans</code><br /><code>user_guess_jelly_beans</code> |

<span class="title">Feedback?</span>

A list of reserved keywords in the language are shown below:

Table 2.2.2: Python 3 reserved keywords.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><pre><code>False      await      else       import     pass
None       break      except     in         raise
True       class      finally    is         return
and        continue   for        lambda     try
as         def        from       nonlocal   while
assert     del        global     not        with
async      elif       if         or         yield</code></pre></td>
</tr>
</tbody>
</table>

<span class="title">Feedback?</span>

Source: <a
href="http://docs.python.org/3/reference/lexical_analysis.html#keywords"
target="_blank">http://docs.python.org/3/reference/lexical_analysis.html</a>