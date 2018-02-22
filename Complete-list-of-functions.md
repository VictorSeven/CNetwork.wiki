#CNetwork API list

This is the complete list of implemented functions in CNetwork. Most of them are explained in the home wiki page. 
The list is presented here so the user can have the declaration of all the functions. Detailed information can be found in-code when calling the functions.


# Directed network

```c++
void add_nodes(int n);
bool remove_node(int index);



void add_link(int from, int to);
void add_link(int from, int to, B w);
bool remove_link(int from, int to);




double mean_degree(int type);
void degree_distribution(vector<int> &distribution, int type, bool normalized = false);
void degree_correlation(vector<int> &distribution, vector<double> &correlation,  int type, bool normalized = false);


void breadth_first_search(int node, vector<int> &dist);
void component_nodes(int index, vector<int> &list_nodes, int comp_size = -1);
void component_size(vector<int> &node_in_this_component, vector<int> &size_of_components);
int largest_component_size();
double average_pathlenght();
double average_pathlenght_component(int component_index, int comp_size = -1);



void create_albert_barabasi(int n, int m0, int m, unsigned int random_seed = 123456789);
void create_configurational(int nodes, int kmin, double gamma, unsigned int random_seed);
void create_watts_strogatz(int nodes, int regular_connections, double p, unsigned int random_seed);
void create_erdos_renyi(int nodes, double mean_k, unsigned int random_seed=123456789);



int in_degree(int node_index);
int out_degree(int node_index);
int degree(int node_index);



vector<int> get_link(int link_index);
B get_weight(int link_index);
void set_weight(int link_index, B weight);
int get_link_index(int from, int to);



int get_node_count();
int get_link_count();



vector<unsigned int> get_neighs_out(int node_index);
vector<unsigned int> get_neighs_in(int node_index);
int get_out(int node_index, int k);
int get_in(int node_index, int k);



void define_property(string name, string type, bool is_for_nodes);
void set_value(string name, int index, double value);
void set_value(string name, int index,  int value);
void set_value(string name, int index,  bool value);
void set_value(string name, int index,  string value);
double get_value_d(string name, int index);
int get_value_i(string name, int index);
bool get_value_b(string name, int index);
string get_value_s(string name, int index);




void write_graphml(string filename, vector<string> labels = vector<string>());
void write_mtx(string filename);
void read_mtx(string filename);



T& operator[](const int& i);
DirectedCNetwork(int max_size);




vector<double> compute_eigenv(double approx_error, int max_it = 20);

void clear_network();


static const int IN_DEGREE = 0; /// To set the type of degree in some methods
static const int OUT_DEGREE = 1; /// To set the type of degree in some methods
static const int TOTAL_DEGREE = 2; /// To set the type of degree in some methods
```

## Undirected networks

The following functions have been overrided/implemented:

```c++
bool remove_node(int index);
void add_link(int from, int to);
void add_link(int from, int to, B w);
bool remove_link(int from, int to);


double mean_degree();


double clustering_coef(int node_index);
double mean_clustering_coef();


void degree_distribution(vector<int> &distribution, bool normalized = false);
void degree_correlation(vector<int> &distribution, vector<double> &correlation, bool normalized = false);


int in_degree(int node_index);
int out_degree(int node_index);
int degree(int node_index);


vector<unsigned int> get_neighs_out(int node_index);
vector<unsigned int> get_neighs_in(int node_index);
int get_out(int node_index, int k);
int get_in(int node_index, int k);

int get_link_index(int from, int to);


vector<unsigned int> get_neighs(int node_index);
int get_neigh_at(int node_index, int k);

CNetwork(int max_size);

void clear_network();
```


##Shortcuts

The following types have been defined for simplicity:

```c++
using DCNb = DirectedCNetwork<bool, bool>;
using DCNi = DirectedCNetwork<int, bool>;
using DCNd = DirectedCNetwork<double, bool>;

using DWCN = DirectedCNetwork<void, double>;
using DWCNb = DirectedCNetwork<bool, double>;
using DWCNi = DirectedCNetwork<int, double>;
using DWCNd = DirectedCNetwork<double, double>;

using CNb = CNetwork<bool, bool>;
using CNi = CNetwork<int, bool>;
using CNd = CNetwork<double, bool>;

using WCN = CNetwork<void, double>;
using WCNb = CNetwork<bool, double>;
using WCNi = CNetwork<int, double>;
using WCNd = CNetwork<double, double>;
```
