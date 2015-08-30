![Layout](https://sites.google.com/site/dovach/home/%D7%AA%D7%9E%D7%95%D7%A0%D7%94%20%D7%9C%D7%9C%D7%90%20%D7%A9%D7%9D.png)

1.Host Computer get a graph as imput data.

2.Calculates minimal cliques (edges of the graph).

3.Host Computer sends calculated edges to Array of computers.

4.Each of computers calculates the length of maximal clique from an edge that was sent to him.

5.Each of the computers send back the length of max clique that he found.

6.Host Computer recives the data and updates the length of max clique.

7.Host Computer manages the edges that wasn't already send such that he avoid to send qliques that definitely shorter then max clique.