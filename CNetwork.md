Welcome to the CNetwork wiki! This page has all the information you need to use this class in your project.


# Installation

Simply download the cpp class and save it. If you save it into your compiler's headers folder, then you can use it in your code as:

    #include<CNet.cpp>

In other case you can copy it in the same folder of you main cpp file and use 

    #include "path_to_file/CNet.cpp"

# Network construction

First you want to create a CNetwork object using the constructor:

    CNetwork net(int max_network_size, bool is_weighted)

Take in account that the max_network_size is limited to 10<sup>6</sup> inside the class. You can tweak this value (MAX_SIZE, which is defined at the beginning of the code) if you need, but take in account the amount of memory needed for this.

## Pre-built Models

You can create different well-known network models using the class. These are:

        void create_albert_barabasi(int m0, int m, unsigned int random_seed);
        void create_configurational(int nodes, int kmin, double gamma, unsigned int random_seed);
        void create_wats_strogatz(int nodes, int regular_connections, double p, unsigned int random_seed);
        void create_erdos_renyi(int nodes, double mean_k, unsigned int random_seed);

- For the Albert Barabasi network, m0 is the initial number of nodes (which are fully connected between them), and m the number of links that a new node will have. Network will grow until the maximum size defined before (to change in future versions).
- For the configuration network, the first argument gives the number of nodes needed, and gamma is the exponent of the scale-free network (which has to be greater than 2).
- For the Watts-Strogatz model, the number of regular connections is half of the degree of each node in the perfect regular, p=0, network.
- Finally the Erdos-Renyi network is construction using the average degree and the number of nodes.

Note that all the methods require a random seed for the random number generator. Using always the same seed will lead to the same network, which is useful for testing. If you want different networks, be careful to change this number.

## Adding/Removing with nodes and links

In order to create nodes, you first want to allocate the space for the new nodes:

    add_nodes(int number_of_nodes) 

Even if you network has a maximum size of one million nodes, the amount of memory used will be only the used by number_of_nodes and the links between them. 
You can add links as:
 
        void add_link(int from, int to);
        void add_link(int from, int to, double w);

where from and to are the indices of the nodes. When you add N nodes to the network, you have nodes labelled as 0,1,2...N-1. You can also put a weight to the link. This will allocate a new link in memory.

It is also possible to remove nodes and links. For the first,

    bool remove_node(int index);
    bool remove_link(int from, int to);

delete the node with the index, and returns true if it the node exists. The same holds for the links.
