## My SQL Format
Example code:

1. 内容区和关键字区
2. 所有的关键字里('select', ',',  'from', 'where')，select最长，所以保证了只要select有足够的indention，其他都会有。而select又刚好是一段SQL query的开始。
3. ',' 作为关键字，是为了（结构扁平化，','不再作为select或者group by的下一级关键字）（减少indent的量，可以让单行写得更多）
4. 语法要灵活，一个经典的例子(supported by PEP8: a = 1 + 3*4 b = (1+3) * 4)空格的关键是显示运算的层级，而不是特定的某个运算符。
5. 如果不长，写成一行也行，比如: from (select a, b from dat where a > 2).case when更是根据长度灵活判断
6. left join的话, left 算是关键字, group by的话，group算是关键字。
7. with里面的要缩进，主要是因为可以编辑好之后整体缩进（用IDE，里面有indent和redent），操作上不是很麻烦。