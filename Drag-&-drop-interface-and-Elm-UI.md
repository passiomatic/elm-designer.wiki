Using the drag & drop interface for Elm Designer works mostly fine. A lot of Elm UI primitives are written naturally as a multi-way tree and are translated at runtime to the browser DOM tree.  

There are a few odds things that do not fit this tree model and this causes discrepancies in the editor. 

## Nearby elements (above, left, etc.) 

These in Elm UI are not direct children of the parent element. Instead, such elements are added as attributes, using the `above` and similar functions: https://package.elm-lang.org/packages/mdgriffith/elm-ui/latest/Element#above. It is not clear how to represent this scenario in the outline UI. 

Technically an element above another doesn't have a parent-child relation with the latter. For now Elm Designer needs a common parent to position one element relative to its siblings.

## Text inputs and sliders 

Input widgets are generally made of multiple pieces, typically a input plus a label, which sometimes has a `Label msg` type (https://package.elm-lang.org/packages/mdgriffith/elm-ui/latest/Element-Input#text)  while other times has a `Element msg` type (https://package.elm-lang.org/packages/mdgriffith/elm-ui/latest/Element-Input#button). 

Elm Designer groups these pieces together and emit the most common usage: an input element with a textual label. Other solutions would be:

* We could split the `input` and the `label` into two document nodes and allow the label to be a direct children on the input - but this feels a bit strange since `input` doesn't _contain_ the label.
* We could think about the text input as a node with two children: an `input` and a textual `label`. This potentially creates a node without a text input but with a label, which cannot even be serialized in Elm UI, while the opposite is true (https://package.elm-lang.org/packages/mdgriffith/elm-ui/latest/Element-Input#labelHidden).

## Paragraphs are monolithic 

Paragraphs is Elm Designer are just plain text. That is: 

```
type NodeType
    ...
    | ParagraphNode TextData

type alias TextData =
    { text : String
    }
```

Instead, in Elm UI, a paragraph can [contain multiple elements](https://package.elm-lang.org/packages/mdgriffith/elm-ui/latest/Element#paragraph) with different alignments.

This would complicate the WYSIWYG editor a lot and currently user cannot format paragraph text at all. We could allow markdown formatting or a simple Medium-style pop-up "formatting bar" with simple Bold, Italic, etc. styling. 


