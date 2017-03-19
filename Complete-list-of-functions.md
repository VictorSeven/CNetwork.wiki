This is the complete list of implemented functions in CNetwork. Most of them are explained in the home wiki page. The list is presented here so the user can have the declaration of all the functions:

```c++

void add_nodes(int n);
bool remove_node(int index);
void add_link(int from, int to);
void add_link(int from, int to, double w);
bool remove_link(int from, int to);
void create_adjacency_matrix();

double mean_degree();
double clustering_coef(int node_index);
double mean_clustering_coef();
void bread_first_search(int node, vector<int> &node_indices, vector<int> &dist);
int component_size(vector<int> &node_in_this_component, vector<int> &size_of_components);
vector<int> degree_distribution();
vector<double> degree_correlation(vector<int> &distribution);
double average_pathlenght();

void create_albert_barabasi(int m0, int m, unsigned int random_seed);
void create_configurational(int nodes, int kmin, double gamma, unsigned int random_seed);
void create_wats_strogatz(int nodes, int regular_connections, double p, unsigned int random_seed);
void create_erdos_renyi(int nodes, double mean_k, unsigned int random_seed);

int degree(int node_index);
vector<int> get_link(int link_index);
double get_weight(int link_index);
int get_link_index(int from, int to);
int get_node_count();
int get_link_count();
vector<unsigned int> get_neighs(int node_index);
int get_num_neighs(int node_index);
int get_neigh_at(int node_index, int k);
int get_a(int i, int j);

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

//Templated CNetwork<class_type>
void set_value(int index, class_type val);
class_type get_value(int index); 

CNetwork(int max_size, bool weight);

```