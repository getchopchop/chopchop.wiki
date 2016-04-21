# Best Practices

## Atomic Design
Atomic design is a methodology used to construct web design systems. There are four distinct stages in atomic design:

### Atoms
In chemistry, atoms are the basic building blocks of matter. They have distinct properties and can't be broken down further without losing their meaning.

Translated to interfaces, atoms are basic tags, such as form labels, inputs or buttons. They also include more abstract elements like color palettes, fonts, and animations.

Atoms are abstract and aren't often terribly useful on their own, but they provide a useful reference and allow you to see all your global styles laid out at a glance.

### Molecules
In chemistry, molecules are groups of atoms bonded together, which take on new properties as a result.

In interfaces, molecules are groups of elements that function together as a unit. For example, a form label, search input, and button atom can combine them together to form a search form molecule.

Building up from atoms to molecules encourages a “do one thing and do it well” mentality, and encourages creating reusable interface patterns.

### Organisms
Organisms are groups of molecules (and possibly atoms) joined together to form distinct section of an interface.

Organisms can consist of similar and/or disparate molecule types. For example, a masthead organism might consist of a logo, navigation, and search form, while a “product grid” organism might consist of the same product info molecule repeated over and over.

Building up from molecules to organisms encourages creating standalone, portable, reusable components.

### Templates
With templates, we break our biochemistry analogy to get into language that makes more sense to clients and final output.Templates are comprised mostly of organisms combined together to form page-level objects.

Templates provide context for these relatively abstract molecules and organisms, which is helpful for designers and clients alike.

Templates mostly focus on content structure (such as character length, image size, etc) rather than the actual content.

[More information about Atomic Design][1]

## BEM
BEM – meaning block, element, modifier – is a front-end naming methodology thought up by the guys at Yandex. It is a smart way of naming your CSS classes to give them more transparency and meaning to other developers. They are far more strict and informative, which makes the BEM naming convention ideal for teams of developers on larger projects that might last a while.

The naming convention follows this pattern:

```css
.block {}
.block__element {}
.block--modifier {}
```

- `.block` represents the higher level of an abstraction or component.
- `.block__element` represents a descendent of .block that helps form .block as a whole.
- `.block--modifier` represents a different state or version of .block.

The reason for double rather than single hyphens and underscores is so that your block itself can be hyphen delimited

[More information about BEM][2]

## Namespace
When we work at scale, we often find that we spend a large amount of our time reading, maintaining, and refactoring existing code, rather than writing and adding new features. This is the reason we focus so much on things like architectures, naming conventions, methodologies, preprocessors, scalability, etc.: because writing CSS is easy; looking after it is not.

What we want is to be able to write code that is as transparent and self-documenting as possible. Transparency means that it is clear and obvious (to others) in its intent; self-documenting means that we don’t have to lose time to writing and reading lengthy, supplementary documentation.

For parts of Chop Chop we are using namespaces. Namespaces are letter prefixes that indicate that those classes have certain characteristics. BEM helps us understand the structure of the HTML and CSS whereas namespaces help us understand the functionality of those classes.

We use the following prefixes:

- `u-` stands for utilities. You will find the CSS for all these classes inside the utility folder. These are single function classes and are designed to override any other styles. This means that many utilities have `!important` declared. Examples include colours, responsive images, containers and lists.
- `g-` stands for grids.
- `l-` stand for layouts.
- `o-` stand for organisms.

[Here is a good resource about namespaces][3]. We don’t use them all but the logic behind them is the same.

[1]:	http://patternlab.io/about.html
[2]:	http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/
[3]:	http://csswizardry.com/2015/03/more-transparent-ui-code-with-namespaces/