# TSyntaxTextBox : RichTextBox
Es un cuadro de texto, similar a la de un RichTextBox, pero con un sistema amigable de formateo personalizable por palabras.

![](https://github.com/Tilation/ImagenesPublicas/blob/main/Anotaci%C3%B3n%202020-10-20%20203953.png)
### Métodos
```CSharp
public void SetHighlights(List<SyntaxHighlight> NewHighlights);
public void AddHighlight(SyntaxHighlight NewHighlight);
public void ClearHighlights();
```
#### • public void SetHighlights(List<SyntaxHighlight> NewHighlights)
Toma una lista de SyntaxHighlight y reemplaza la lista actual.
#### • public void AddHighlight(SyntaxHighlight NewHighlight)
Agrega un SyntaxHighlight a la lista actual.
#### • public void ClearHighlights()
Limpia la lista de SyntaxHighlight.
### • struct SyntaxHighlight
```CSharp
public struct SyntaxHighlight
{
    public string StringMatch;
    public Color TextColor;
    public FontStyle Style;
    public Color BackColor;

    // Constructores
    public SyntaxHighlight(string stringMatch, Color textColor);
    public SyntaxHighlight(string stringMatch, Color textColor, FontStyle style);
    public SyntaxHighlight(string stringMatch, Color textColor, Color? backColor = null, FontStyle style = FontStyle.Regular);
}
```
## Ejemplo:
```CSharp

List<SyntaxHighlight> highlights = new List<SyntaxHighlight>()
{
    new SyntaxHighlight("int"           , Color.Blue    , FontStyle.Bold),
    new SyntaxHighlight("string"        , Color.Blue    , FontStyle.Bold),
    new SyntaxHighlight("String"        , Color.Green   , FontStyle.Bold),
    new SyntaxHighlight("GraphicsPath"  , Color.Green   , FontStyle.Bold)
};
SetHighlights(highlights);
```

![](https://github.com/Tilation/ImagenesPublicas/blob/main/14.gif)