display:flex;
flex-direction:row;(to display horizontally)(default)
flex-direction:row-reverse;(to display horizontally reversed)
flex-direction:column;(to display vertically)
flex-direction:column-reverse;(to display vertically reversed)
justify-content:space-around;(to display elements with equally distributed space)
justify-content:flex-start;(to keep all elements in left for row and top for column)
justify-content:flex-end;(to keep all elements in right for row and bottom for column)
justify-content:center;(to keep all elements in middle)
flex-wrap:wrap;(flex will cover all over-flowing elements)
flex-wrap:wrap-reverse;(flex will cover all over-flowing elements in reverse order)
flex-wrap:nowrap;(if you don't want to wrap)
a. align-items 
we use flex-grow and flex-shrink property only with align-items by default its 0.(can't use it together) 
flex-grow:1;

align-items: strech(by default) center,flex-start,flex-end . 
b.align-content= It is also used to align items along the cross axis. It works only when flex is wrapped around multiple lines.
align-content:space-around,flex-start,flex-end,space-around,strech,center,
flex-basis:100;(default 120px)
order:1,2,3,4...-1,-2
align-self:flex-start,flex-end, center