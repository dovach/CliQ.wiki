#Performance

As instructed, we focused our efforts for performance improvements in simple and small changes. 
## First Try 
One of the execution parameters is the minimal clique size, which means that vertices that have less "neighbors" then the given parameter - do not need to be checked since they cannot be a part of any relevant clique.
So, we tried to save time by leaving-out vertices that have less neighbors then the minimal requirement.
At first we tried to implement this at the very beggining of the program - where the file is processed into a graph, but this required significant changes and seemed to lose a lot (all vertices with less then the minimal size were not inserted into the graph) and gain very little efficiency' if at all.
## Second Try 
Eventually the most efficient improvement eas gained by changing the AllC_seed method as follows:

###Original code
	Vector<Clique> allC_seed(Clique edge, int min_size, int max_size) {
		Vector<Clique> ans = new Vector<Clique>();
		ans.add(edge);
		int i=0;
			//	int size = 2;
		while (ans.size()>i) {
			Clique curr = ans.elementAt(i);
			if(curr.size()<max_size) {
				VertexSet Ni = curr.commonNi();
				for(int a=0;a<Ni.size();a++) {
					Clique c = new Clique(curr,Ni.at(a));
					ans.add(c);
				}
			}
			else {i=ans.size();} // speedup trick 
			i++;
		}
		return ans;
	}  

###Improved code
 	Vector<Clique> allC_seed(Clique edge, int min_size, int max_size) {    
    		Vector<Clique> ans = new Vector<Clique>();    
    		ans.add(edge);    
    		int i = 0;    
    		// int size = 2;    
    		while (ans.size() > i) {    
    			Clique curr = ans.elementAt(i);    
    				if (curr.size() < max_size) {    
    					VertexSet Ni = curr.commonNi();     
    						for (int a = 0; a < Ni.size(); a++) {    
    							Clique c = new Clique(curr, Ni.at(a));    
    							ans.add(c);   
    						}   
    					}   
    	 		 else {   
    				i = ans.size();} // speedup trick   
    				i++;   
        		}   
     		return ans;   
        	}
  
##Profiler Results:
We used two similar NetBeans profilers:
Linux NetBeans Profiler (for first two benchmarks)  
Windows NetBeans Profiler (for third benchmark)

###Benchmark: TH=0.75, Min=6, Max=10
Very little changes, if any.

####Original code:
![0.75,6,10]
(https://sites.google.com/site/dovach/home/Telemetry_benchmark6_10_075.png)
####Improved code:
![0.75,6,10]
(https://sites.google.com/site/dovach/home/Telemetry1_benchmark6_10_075.png)

###Benchmark: TH=0.75, Min=10, Max=20
Small changes can already be seen.

####Original code:
![0.75,10,20]
(https://sites.google.com/site/dovach/home/Telemetry_benchmark10_20_075.png)
####Improved code:
![0.75,10,20]
(https://sites.google.com/site/dovach/home/Telemetry1_benchmark10_20_075.png)

###Benchmark: TH=0.7, Min=17, Max=20
At this benchmark the performance has been improved dramatically. Tests showed even more impressive results with even higher clique-size values but these cannot be measured since the slower code takes too much time and resources to be profiled.

####Original code:
![0.7,17,20]
(https://sites.google.com/site/dovach/cliqpic/SLOW%20CALL%20TREE.png)
####Improved code:
![0.7,17,20]
(https://sites.google.com/site/dovach/cliqpic/FAST%20CALL%20TREE.png)
####Original code:
![0.7,17,20]
(https://17c64c10-a-62cb3a1a-s-sites.googlegroups.com/site/dovach/cliqpic/SLOW%20THREADS.png)
####Improved code:
![0.7,17,20]
(https://17c64c10-a-62cb3a1a-s-sites.googlegroups.com/site/dovach/cliqpic/FAST%20THREADS.png)
####Original code:
![0.7,17,20]
(https://17c64c10-a-62cb3a1a-s-sites.googlegroups.com/site/dovach/cliqpic/SLOW%20TELEMETRY.png)
####Improved code:
![0.7,17,20]
(https://17c64c10-a-62cb3a1a-s-sites.googlegroups.com/site/dovach/cliqpic/FAST%20TELEMETRY.png)
####Original code:
![0.7,17,20]
(https://17c64c10-a-62cb3a1a-s-sites.googlegroups.com/site/dovach/cliqpic/SLOW%20MEM.png)
####Improved code:
![0.7,17,20]
(https://17c64c10-a-62cb3a1a-s-sites.googlegroups.com/site/dovach/cliqpic/FAST%20MEM.png)

#Max Clique Size
 Also required, a method for returning the size of the largest clique has been created.
This method return an int, but when used with the existing allC_seed method - can return all of the Graph's maximal-size cliques .

	private int maxCliqueSizeByEdge(Clique edge) {  
		Stack<Clique> ans = new Stack<Clique>();  
        ans.push(edge);  
        int maxSize = 2;  
        while (!ans.isEmpty()) {  
            Clique curr = ans.pop();  
            if (maxSize < curr.size()) {  
                maxSize = curr.size();  
            }  
            if (maxSize < curr.size() + curr.commonNi().size()) {  
                VertexSet Ni = curr.commonNi();  
                for (int a = 0; a < Ni.size(); a++) {  
                    Clique c = new Clique(curr, Ni.at(a));  
                    ans.push(c);  
                }  
            }  
        }  
        return maxSize;  
		}   
	public int maxCliqueSize(){  
        int ans = 2;  
        int tmpSize=2;  
        Clique.init(this);  
        Vector<VertexSet> C0 = allEdges(); // all edges all cliques of size 2/  
        int len = C0.size();  
        for(VertexSet v : C0){  
            Clique edge = new Clique(v.at(0), v.at(1));  
            tmpSize = maxCliqueSizeByEdge(edge);  
            if (ans<tmpSize) ans=tmpSize;  
        }  
        return ans;  
	}  

#Distributed Computing Framework

![Layout](https://sites.google.com/site/dovach/home/%D7%AA%D7%9E%D7%95%D7%A0%D7%94%20%D7%9C%D7%9C%D7%90%20%D7%A9%D7%9D.png)

1.Host Computer get a graph as imput data.  
2.Calculates minimal cliques (edges of the graph).  
3.Host Computer sends calculated edges and the length of maximal clique that already
have been found to Array of computers 
(Note: at the first time the length will be 2)
(Optional: Host computer can send array of edges each time it may increase the performance).  
4.Each of computers calculates the length of maximal clique from a given edge.
5.Computers send back the length of max clique that was found.  
6.Host Computer receives the data and updates the length of max clique if there was a clique that bigger
then maximal clique it updates maximal clique variable.  