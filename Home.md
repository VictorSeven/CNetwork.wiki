Welcome to the CNetwork wiki! This page has all the information you need to use this class in your project.


# Installation

Simply download the cpp class and save it. If you save it into your compiler's headers folder, then you can use it in your code as:

```c++
#include<CNet.cpp>
```

In other case you can copy it in the same folder of you main cpp file and use 

```c++
#include "path_to_file/CNet.cpp"
```

The code has to be compiled for C++11, since it makes heavy use of STL functions.

# Network construction

First you want to create a CNetwork object using the constructor:

```c++
CNetwork<type> net(int max_network_size, bool is_weighted)
```

Take in account that the max_network_size is limited to 10<sup>6</sup> inside the class. You can tweak this value (MAX_SIZE, which is defined at the beginning of the code) if you need, but take in account the amount of memory needed for this.

The `type` is to indicate a data type for the nodes. They can store any class you want. This is used to run dynamics over the network.
If you don't worry about it, you can leave it as `CNetwork<>` in which case the `int` type is selected. Next versions will include a specialization in order to make this default type as `void`.   

## Pre-built Models

You can create different well-known network models using the class. These are:

```c++
void create_albert_barabasi(int m0, int m, unsigned int random_seed);
void create_configurational(int nodes, int kmin, double gamma, unsigned int random_seed);
void create_wats_strogatz(int nodes, int regular_connections, double p, unsigned int random_seed);
void create_erdos_renyi(int nodes, double mean_k, unsigned int random_seed);
```

- For the Albert Barabasi network, m0 is the initial number of nodes (which are fully connected between them), and m the number of links that a new node will have. Network will grow until the maximum size defined before (to change in future versions).
- For the configuration network, the first argument gives the number of nodes needed, and gamma is the exponent of the scale-free network (which has to be greater than 2).
- For the Watts-Strogatz model, the number of regular connections is half of the degree of each node in the perfect regular, p=0, network.
- Finally the Erdos-Renyi network is construction using the average degree and the number of nodes.

Note that all the methods require a random seed for the random number generator. Using always the same seed will lead to the same network, which is useful for testing. If you want different networks, be careful to change this number.

## Adding/Removing nodes and links

In order to create nodes, you first want to allocate the space for the new nodes:

```c++
add_nodes(int number_of_nodes) 
```

Even if you network has a maximum size of one million nodes, the amount of memory used will be only the used by number_of_nodes and the links between them. 
You can add links as:

```c++ 
void add_link(int from, int to);
void add_link(int from, int to, double w);
```

where from and to are the indices of the nodes. When you add N nodes to the network, you have nodes labelled as 0,1,2...N-1. You can also put a weight to the link. This will allocate a new link in memory.

It is also possible to remove nodes and links. For the first,

```c++
bool remove_node(int index);
bool remove_link(int from, int to);
```

delete the node with the index, and returns true if it the node exists. The same holds for the links.

# Exploring the Network

## Node/Links properties

The class has some function to compute network properties. For single nodes:

```c++
int degree(int node_index);
double clustering_coef(int node_index);
void bread_first_search(int node, vector<int> &node_indices, vector<int> &dist);
```

First one gives the degree of the node, second is a computation of the clustering coefficient, and last one computes the distance to all other nodes in the network. Distance to node j is in dist[j]. This will have value -1 if the node is not accesible.

For individual links, the functions are pretty self-explanatory:

```c++
int get_link_count();
double get_weight(int link_index);
int get_link_index(int from, int to);
```

## Analyzing global properties

Usually one wants to know also some global properties of the network, so there functions for computing the average clustering coefficient, as well as analyzing the degree distribution:

```c++
double mean_clustering_coef();
double average_pathlenght();
int component_size(vector<int> &node_in_this_component, vector<int> &size_of_components);
vector<int> degree_distribution();
double mean_degree();
vector<double> degree_correlation(vector<int> &distribution);
```

The component_size function is useful to know if the network is connected or not. It will return a vector with a node of every component, as well as the size of the component. The component can be obtained using breadth first search, since in an undirected all the accesible nodes are in the same network component. 
The degree correlation function has to compute the distribution also. Calling `degree_correlation(distribution)` is then equivalent (but slower) to make `distribution = degree_distribution()`. If you need both vectors, calling only the correlation function will run faster.

## Working with neighbours

A very common task is to get neighbours of a node. This can be done using the functions

```c++
vector<unsigned int> get_neighs(int node_index);
int get_neigh_at(int node_index, int k);
```

First one will return a vector filled with the neighbours' indices of node_index to work with them. The second one gives the k-th neighbour of the node_index. Since a node has a number of neighbours equal to its degree, a common way to access and work with this nodes is

```c++
for (i=0; i < degree(node_index); i++)
{
       cout << "The " << i << "-th neighbour of " << node_index << " is " << get_neigh_at(node_index, i) << endl;
}
```

The order of `get_neigh_at` is only _O(1)_ since CNetwork architecture is simply this, storing the neighbours of every node.

## Dynamics

In order to run some dynamics over the network, each node has a property assigned. The type of the property is given by the template. For example,

```c++
CNetwork<int> net_i(1000, false); //Nodes have an int property
CNetwork<vector<double>> net_v(1000, false); //Every node has a vector<double> property
```

If you don't want to specify a type you can use `CNetwork<>`, which is equivalent to the int type (it will be `void` in future versions to avoid storing unused space). 

Then, you can simply operate with the properties:

```c++
net_i.set_value(4, 256); //Node 4 will have value 256
int number = net_i.get_value(4); //256
    
net_v.set_value(20, {0.5,1.5,2.5}); //Assign a vector<double> to node 20
vector<double> v = net_v.get_value(20); //Get the vector 
```

This property will not be exported with the network, and it is implemented purely for the dynamics.

# Import and Export

Finally, it is important to be able to export and import data. To import data, this should be saved in MTX format. This is the one employed at the [network repository](http://networkrepository.com/). It is defined as:

```
%Comments of first lines
%Then we write: number of nodes, number of nodes, number of links
%And after that we write: from, to, weight (optional)
100 100 3
0 1 0.23
0 5 0.56
16 58 0.89
``` 

This format was created to represent a general NxM sparse matrix. Although most programs don't have a MTX exporter, there are many similar formats which write data as from-to-weight or simply from-to. Simply eliminating commas and adding the number of nodes and links will be enough. 

Then we can do:

```c++
CNetwork<> net(100);
net.read_mtx("my_network.mtx");
```

in order to import all the data in the CNetwork class. In addition to that, it is also possible to export:

```c++
net.write_graphml("graph_export", labels);
net.write_mtx("mtx_export");
```

where `labels` is a string vector which is used to store additional information. In particular, labels are an alternative name for the node, instead of the index.

## Adding properties to the net

In CNetwork is possible to add additional properties to the nodes and links. This properties are intended to be useful for the visualization and export of the data of the graph, in contrast with the node values explained in the __Dynamics__ section. 

A new property can be created like this:

```c++
net.define_property("double_prop", "double", true);
net.define_property("int_prop", "int", true);
net.define_property("bool_prop", "bool", true);
net.define_property("string_prop", "string", true);
```

where only this four kinds of properties are the only ones allowed. First argument is the name of the property, and last one is `true` if it is a property for nodes. If false, it will be assigned to edges.

Take in account that you have to create the properties *after* the creation of the network. Any change of the network topology (such as adding a node or removing a link) will result in errors when dealing with the properties.

You can easily set the values for the properties:

```c++
for (i=0; i < net.get_node_count(); i++)
{
    net.set_value("double_prop", i, 0.02*i);
    net.set_value("int_prop", i, i);
    net.set_value("bool_prop", i, bool(i%2)); 
    net.set_value("string_prop", i, (string)"hola");
}
```
where the first argument is the name of an existing property, next, the index of the node, and then the property. In the case of `string` variables it is very important to add the cast in order to avoid confusion with the boolean version of the function.
It is possible to retrieve the values. Since different return types cannot be overloaded in C++, the name of the getters is slightly different for each type:

```c++
net.get_value_d("double_prop", i);
net.get_value_i("int_prop", i);
net.get_value_b("bool_prop", i);
net.get_value_s("string_prop", i);
```

All the defined properties will be exported to the Graphml format when the method `write_graphml` is called. You can use them to to export some information.

A side note: this property implementation could be also used to handle dynamical properties of the network if needed. Take in account that this properties are implemented through a map so it may run a bit slower than the values for nodes provided in the template (read above: Network Dynamics). In addition to that, the node value allow for arbitrary class property, and here only some native types can be used. Moreover, the network cannot change its topology while using the properties, so it is completely unuseful in this cases -in contrast with the node value.

