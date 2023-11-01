# **THE MATHJUTIL WIKI!**

**WARNING!**
CERTAIN FEATURES MAY BE DEPRECATED IN THE FUTURE

_**THIS IS A JAVA PROJECT! DO NOT DISTRIBUTE LICENSE: EPL-2.0**_

_**THIS WIKI IS UPDATED TO BUILD MATHJUTIL 0.0.5**_

[LICENSE](https://github.com/CoolDuderCoder/MathJUtil/blob/main/LICENSE)

## How To Do Math With MathJUtil
Well Most Standard Math Operations With Be In _`org.MathJUtil`_

Such As Classes Like _`MathUtil`_ class

In The _`MathUtil`_ class We Can Do Functions That Are In The _`MathUtil`_ class Like _`cos, sin, clamp, floor, ceil, etc`_

## How To Do Special Operations

Most Special Operations Will Be In There Own Package In _`org.MathJUtil`_

Such As _`org.MathJUtil.Vectors`_ In There Are Vector Classes To Do Vector Operations

Heres A Code Example

    import org.MathJUtil.Vectors.Vector2f;

    public static void main(String[] args)
    {
         Vector2f vec2 = new Vector2f(0, 0);
         Vector2f.set(vec2, Vector2f.add(vec2, 1));
         System.out.println(Vector2f.toString(vec2));
    }

output `(1, 1)`


## New Features ?
_`Range`_