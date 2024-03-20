# Modul 1 - Algoritma Searching

**Authors**

[@sulthanrafliansyah](https://www.github.com/sulthanraflyy)

# Algoritma Searching dalam AI

Kecerdasan Buatan adalah tentang menciptakan program komputer yang bisa bertindak pintar, seperti manusia. Salah satu cara komputer bertindak pintar adalah dengan menggunakan algoritma pencarian, yang mirip dengan kita mencari sesuatu.

Permasalahan Algoritma Searching terdiri dari: 
- **A State Space** (Keadaan Sekarang)
Himpunan dari semua keadaan yang mungkin di mana anda bisa berada.
- **A Start State** (Sebuah Keadaan Awal)
Keadaan di mana pencarian dimulai.
- **A Goal State**
Sebuah fungsi yang melihat keadaan saat ini dan mengembalikan apakah keadaan tersebut merupakan keadaan tujuan.
- **Solution** 
Solusi untuk masalah pencarian adalah urutan tindakan, yang disebut rencana yang mengubah kondisi awal ke kondisi tujuan.
- Rencana ini dicapai melalui Algoritma Searching.

**Perumpamaan**

Bayangkan jika kamu berada di sebuah labirin. Labirin itu adalah *state space* (ruang keadaan), tempat di mana kamu bisa berada. Awalnya, kamu mulai di satu titik dalam labirin, itu adalah *start state* (keadaan awalmu). Tujuanmu adalah menemukan jalan keluar dari labirin, yang merupakan *goal state* (keadaan tujuanmu).

Solusi untuk keluar dari labirin adalah rencana, seperti mengikuti petunjuk dari awal hingga akhir. Misalnya, berbelok ke kanan, kemudian ke kiri, dan seterusnya, hingga kamu keluar dari labirin.

Algoritma pencarian adalah cara kita menemukan rencana tersebut. Misalnya, kita bisa mencoba satu langkah ke depan, kemudian memeriksa apakah kita sudah sampai di luar labirin. Jika belum, kita mencoba langkah lainnya. Begitu seterusnya hingga kita menemukan rencana yang benar untuk keluar.


## Jenis Algoritma Searching
Ada terlalu banyak algoritme pencarian yang hebat di luar sana untuk dimuat dalam satu modul. Sebagai gantinya, modul ini akan membahas 6 algoritme pencarian dasar, dibagi menjadi dua kategori, seperti yang ditunjukkan di bawah ini. 

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/25b7ecb5-8e14-4e9d-a475-d6fc0841301e)

# Uninformed Search Algorithms
Pada bagian ini, kita akan membahas tentang metode searching yang tidak mengetahui apa pun tentang tujuan selain apa yang diberikan dalam soal itu sendiri. Metode-metode ini sering disebut *"blind search"* karena mereka tidak memiliki informasi khusus. Metode ini hanya menghasilkan gerakan-gerakan yang mungkin dan terus mencoba hingga menemukan tujuannya.

Kita akan membahas tiga jenis pencarian ini pada modul 1:

1. Depth First Search
2. Breadth First Search
3. Uniform Cost Search

#### Untuk masing-masing pencarian ini, kita akan memiliki:
- Sebuah **problem graph**, yang berisi node awal S dan node tujuan G.
- Sebuah **strategi**, yang menggambarkan cara bagaimana graf akan dilalui untuk mencapai G.
- Sebuah **fringe**, yang merupakan sebuah struktur data yang digunakan untuk menyimpan semua keadaan (node) yang mungkin untuk dilalui dari keadaan saat ini.
- Sebuah **tree**, yang dihasilkan ketika melakukan perjalanan ke node tujuan.
- Sebuah **solution plan**, yang merupakan urutan dari node-node dari S ke G.

## Depth First Search
Depth-first search (DFS) adalah sebuah algoritma untuk menelusuri atau mencari struktur data *tree* atau *grapH*. Algoritme ini dimulai dari **root node** (memilih beberapa node sembarang sebagai node akar dalam kasus graf) dan menjelajahi sejauh mungkin di sepanjang setiap cabang sebelum melakukan penelusuran balik. Algoritma ini menggunakan strategi **Last-In-First-Out** dan karenanya diimplementasikan menggunakan **stack**.

#### Contoh:
- **Question**
Which solution would DFS find to move from node S to node G if run on the graph below? 

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/9198416f-0993-4579-92c4-74d4afb252e6)

- **Solution & Path**
S -> ... -> G 

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/4dc21ce8-f926-470b-a7ca-7e29d5252537)   

#### Code DFS in Python
```python3
# Python3 program to print DFS traversal
# from a given graph
from collections import defaultdict

# Kelas ini merepresentasikan sebuah graf yang diarahkan
# menggunakan representasi daftar kejadian
class Graph:

	# Konstruktor
	def __init__(self):

		# Kamus default untuk menyimpan graf
		self.graph = defaultdict(list)

	# Fungsi untuk menambahkan tepi ke graf
	def addEdge(self, u, v):
		self.graph[u].append(v)

	# Fungsi yang digunakan oleh DFS
	def DFSUtil(self, v, visited):

		# Tandai node saat ini sebagai sudah dikunjungi
		# dan cetak
		visited.add(v)
		print(v, end=' ')

		# Panggil rekursif untuk semua titik ujung
		# yang berdekatan dengan titik ini
		for neighbour in self.graph[v]:
			if neighbour not in visited:
				self.DFSUtil(neighbour, visited)

	# Fungsi untuk melakukan penelusuran DFS. Ini menggunakan
	# DFSUtil() rekursif
	def DFS(self, v):

		# Buat himpunan untuk menyimpan node yang sudah dikunjungi
		visited = set()

		# Panggil fungsi bantu rekursif
		# untuk mencetak penelusuran DFS
		self.DFSUtil(v, visited)

# Kode pengguna
if __name__ == "__main__":
	g = Graph()
	g.addEdge(0, 1)
	g.addEdge(0, 2)
	g.addEdge(1, 2)
	g.addEdge(2, 0)
	g.addEdge(2, 3)
	g.addEdge(3, 3)

	print("Berikut adalah Penelusuran Depth First (dimulai dari node 2)")
	
	# Panggilan fungsi
	g.DFS(2)

# Kode ini disumbangkan oleh Neelam Yadav

```
## Breadth First Search
Breadth-first search (BFS) adalah sebuah algoritma untuk menelusuri atau mencari struktur data *tree* atau *graph*. Algoritma ini dimulai dari **root node** (atau beberapa node sembarang dari sebuah graf, kadang-kadang disebut sebagai **'search key'**), dan menjelajahi semua node tetangga pada kedalaman saat ini sebelum beralih ke node pada tingkat kedalaman berikutnya. Hal ini diimplementasikan dengan menggunakan sebuah **queue**.

#### Contoh:
- **Question**
Which solution would BFS find to move from node S to node G if run on the graph below? 

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/86beb32b-4fa6-4b47-9de6-bde94dd1f248)

- **Solution & Path**
S -> ... -> G 

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/e042d9fc-9efb-4eac-8c2f-11739dae9745)

#### Kode BFS dalam Python3
```python3
from collections import defaultdict, deque

# Kelas untuk merepresentasikan sebuah graf menggunakan daftar kejadian

class Graph:
	def __init__(self):
		self.adjList = defaultdict(list)

	# Fungsi untuk menambahkan tepi ke graf
	def addEdge(self, u, v):
		self.adjList[u].append(v)

	# Fungsi untuk melakukan penelusuran Breadth First Search pada graf yang direpresentasikan menggunakan daftar kejadian
	def bfs(self, startNode):
		# Buat antrian untuk BFS
		queue = deque()
		visited = [False] * (max(self.adjList.keys()) + 1)

		# Tandai simpul saat ini sebagai sudah dikunjungi dan masukkan ke antrian
		visited[startNode] = True
		queue.append(startNode)

		# Iterasi atas antrian
		while queue:
			# Ambil simpul dari antrian dan cetak
			currentNode = queue.popleft()
			print(currentNode, end=" ")

			# Dapatkan semua simpul tetangga dari simpul yang diambil dari antrian
			# Jika tetangga belum dikunjungi, tandai sebagai sudah dikunjungi dan masukkan ke antrian
			for neighbor in self.adjList[currentNode]:
				if not visited[neighbor]:
					visited[neighbor] = True
					queue.append(neighbor)


# Buat sebuah graf
graph = Graph()

# Tambahkan tepi-tepi ke graf
graph.addEdge(0, 1)
graph.addEdge(0, 2)
graph.addEdge(1, 3)
graph.addEdge(1, 4)
graph.addEdge(2, 4)

# Lakukan penelusuran BFS dimulai dari simpul 0
print("Penelusuran Breadth First dimulai dari simpul 0:", end=" ")
graph.bfs(0)
```
## Uniform Cost Search
UCS berbeda dengan BFS dan DFS karena di sini **cost**   ikut berperan. Dengan kata lain, melintasi sisi yang berbeda mungkin tidak memiliki cost yang sama. Tujuannya adalah untuk menemukan jalur dengan jumlah cost kumulatif yang paling kecil. 

Biaya dari sebuah node didefinisikan sebagai: 
```
cost(node) = biaya kumulatif dari semua node dari root
cost(root) = 0
```

#### Contoh:
- **Question**
Which solution would UCS find to move from node S to node G if run on the graph below? 

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/16d97244-bf81-420d-9e68-70ed2da6ec24)

- **Path & Cost**
S -> ... -> G 

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/3103d267-4ffc-4d93-9a2c-702c5dfb8d3a)

#### Kode UFS dalam Python3
```python3
# Python3 implementation of above approach

# returns the minimum cost in a vector( if
# there are multiple goal states)
def uniform_cost_search(goal, start):
	
	# minimum cost upto
	# goal state from starting
	global graph,cost
	answer = []

	# create a priority queue
	queue = []

	# set the answer vector to max value
	for i in range(len(goal)):
		answer.append(10**8)

	# insert the starting index
	queue.append([0, start])

	# map to store visited node
	visited = {}

	# count
	count = 0

	# while the queue is not empty
	while (len(queue) > 0):

		# get the top element of the
		queue = sorted(queue)
		p = queue[-1]

		# pop the element
		del queue[-1]

		# get the original value
		p[0] *= -1

		# check if the element is part of
		# the goal list
		if (p[1] in goal):

			# get the position
			index = goal.index(p[1])

			# if a new goal is reached
			if (answer[index] == 10**8):
				count += 1

			# if the cost is less
			if (answer[index] > p[0]):
				answer[index] = p[0]

			# pop the element
			del queue[-1]

			queue = sorted(queue)
			if (count == len(goal)):
				return answer

		# check for the non visited nodes
		# which are adjacent to present node
		if (p[1] not in visited):
			for i in range(len(graph[p[1]])):

				# value is multiplied by -1 so that
				# least priority is at the top
				queue.append( [(p[0] + cost[(p[1], graph[p[1]][i])])* -1, graph[p[1]][i]])

		# mark as visited
		visited[p[1]] = 1

	return answer

# main function
if __name__ == '__main__':
	
	# create the graph
	graph,cost = [[] for i in range(8)],{}

	# add edge
	graph[0].append(1)
	graph[0].append(3)
	graph[3].append(1)
	graph[3].append(6)
	graph[3].append(4)
	graph[1].append(6)
	graph[4].append(2)
	graph[4].append(5)
	graph[2].append(1)
	graph[5].append(2)
	graph[5].append(6)
	graph[6].append(4)

	# add the cost
	cost[(0, 1)] = 2
	cost[(0, 3)] = 5
	cost[(1, 6)] = 1
	cost[(3, 1)] = 5
	cost[(3, 6)] = 6
	cost[(3, 4)] = 2
	cost[(2, 1)] = 4
	cost[(4, 2)] = 4
	cost[(4, 5)] = 3
	cost[(5, 2)] = 6
	cost[(5, 6)] = 3
	cost[(6, 4)] = 7

	# goal state
	goal = []

	# set the goal
	# there can be multiple goal states
	goal.append(6)

	# get the answer
	answer = uniform_cost_search(goal, 0)

	# print the answer
	print("Minimum cost from 0 to 6 is = ",answer[0])

# This code is contributed by mohit kumar 29

```

# Informed Search Algorithms
Di sini, algoritme memiliki informasi tentang **goal state**, yang membantu dalam pencarian yang lebih efisien. Informasi ini diperoleh dengan sesuatu yang disebut **heuristic**. 

Pada bagian ini, kita akan membahas algoritma pencarian berikut ini. 
1. Greedy Search
2. A* Tree Search
3. A* Graph Search

#### Search Heuristic
Dalam Informed Search Algorithms, heuristik adalah sebuah fungsi yang memperkirakan seberapa dekat suatu keadaan dengan keadaan tujuan. 

Sebagai contoh - jarak Bali-SBY, jarak LDR, dll. **(Semakin jauh jaraknya, semakin dekat tujuannya)** Beberapa Heuristik yang berbeda digunakan dalam  algoritme informasi yang dibahas di modul ini. 

## Greedy Search
Dalam Greedy Search, kita memperluas node  yang paling dekat dengan goal node. "Kedekatan" ini diestimasi oleh sebuah heuristik h(x). 

```
Heuristik: Sebuah heuristik h didefinisikan sebagai- 
h(x) = Perkiraan jarak node x dari node tujuan. 
Semakin rendah nilai h(x), semakin dekat node tersebut dari tujuan. 
```

#### Strategy
Perluas node yang paling dekat dengan goal state, yaitu perluas node dengan nilai h yang lebih rendah.

#### Contoh:
- **Question**
Find the path from S to G using greedy search. The heuristic values h of each node below the name of the node 

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/c8b3bebd-4ec6-4964-bca0-b3e0b8ef60f1)

- **Solution & Path**
S -> ... -> G 

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/da9c9db2-521f-43af-863e-6e1623b518a9)

#### Advantage: 
Bekerja dengan baik dengan masalah pencarian informasi, dengan lebih sedikit langkah untuk mencapai tujuan.
#### Disadvantage: 
Dapat berubah menjadi DFS yang tidak terarah dalam kasus terburuk. 

#### Kode Greedy Search dalam Pyhton3
```python3
from queue import PriorityQueue

# Fungsi untuk algoritma Greedy Search
def greedy_search(graph, start, goal):
    frontier = PriorityQueue()  # Antrian prioritas untuk menyimpan simpul yang akan dieksplorasi
    frontier.put(start, 0)  # Menambahkan simpul awal ke dalam antrian dengan nilai prioritas 0
    explored = set()  # Set untuk menyimpan simpul yang sudah dieksplorasi
    
    while not frontier.empty():
        current_node = frontier.get()  # Mengambil simpul dengan nilai prioritas terendah dari antrian
        
        if current_node == goal:
            print("Simpul tujuan sudah ditemukan!")
            return True  # Mengembalikan True jika simpul tujuan sudah ditemukan
        
        explored.add(current_node)  # Menandai simpul saat ini sebagai sudah dieksplorasi
        
        for neighbor in graph[current_node]:
            if neighbor not in explored:
                priority = heuristic[neighbor]  # Menggunakan nilai heuristik untuk menentukan prioritas
                frontier.put(neighbor, priority)  # Menambahkan simpul tetangga ke dalam antrian dengan nilai prioritas heuristik
        
    print("Simpul tujuan tidak ditemukan!")
    return False  # Mengembalikan False jika simpul tujuan tidak ditemukan


# Daftar heuristik untuk setiap simpul
heuristic = {
    'A': 9,
    'B': 4,
    'C': 2,
    'D': 5,
    'E': 3,
    'S': 7,
    'G': 0
}

# Graf (dalam bentuk daftar kejadian)
graph = {
    'S': {'A', 'E'},
    'A': {'B', 'C'},
    'B': {'D'},
    'C': {'G'},
    'D': {'G'},
    'E': {'D'}
}

# Titik awal dan tujuan
start_node = 'S'
goal_node = 'G'

# Panggil fungsi greedy search
greedy_search(graph, start_node, goal_node)

```

## A* Tree Search
A* Tree Search, atau yang lebih dikenal dengan A* Search, menggabungkan kekuatan dari uniform-cost search and greedy search. Dalam pencarian ini, heuristiknya adalah penjumlahan cost dalam UCS, yang dilambangkan dengan g(x), dan biaya dalam greedy search, yang dilambangkan dengan h(x). Biaya yang dijumlahkan dilambangkan dengan f(x). 

```
Heuristik: Poin-poin berikut ini harus diperhatikan terkait heuristik dalam pencarian A*. 
f(x) = g(x) + h(x) 

Di sini, h(x) disebut forward cost dan merupakan estimasi dari jarak node saat ini dari node tujuan.
Dan, g(x) disebut backward cost dan merupakan biaya kumulatif dari sebuah node dari root node.
Pencarian A* adalah optimal hanya jika untuk semua node, biaya maju untuk sebuah node h(x) meremehkan biaya aktual h*(x) untuk mencapai tujuan. Sifat dari heuristik A* ini disebut dengan admissibility. 
```

#### Admissibility

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/d9756db8-fbe6-4ed1-8e66-0de97538e7b7)

#### Strategy: 
Choose the node with the lowest f(x) value
#### Contoh:
- **Question**
Find the path to reach from S to G using A* search. 

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/acec4466-eaae-4b8e-9ef3-9bbe2d76a14d)


- **Solution & Path**
| Step | Path | h(x) | g(x) | f(x) |
| ---- | ---- | ---- | ---- | ---- |
|      |      |      |      |      |

S -> ... -> G 

#### Kode A* Tree Search dalam Python3
```python3
from queue import PriorityQueue

# Fungsi untuk algoritma A* Tree Search
def a_star_search(graph, start, goal, heuristic):
    frontier = PriorityQueue()  # Antrian prioritas untuk menyimpan simpul yang akan dieksplorasi
    frontier.put(start, 0)  # Menambahkan simpul awal ke dalam antrian dengan nilai prioritas 0
    explored = set()  # Set untuk menyimpan simpul yang sudah dieksplorasi
    
    while not frontier.empty():
        current_node = frontier.get()  # Mengambil simpul dengan nilai prioritas terendah dari antrian
        
        if current_node == goal:
            print("Simpul tujuan sudah ditemukan!")
            return True  # Mengembalikan True jika simpul tujuan sudah ditemukan
        
        explored.add(current_node)  # Menandai simpul saat ini sebagai sudah dieksplorasi
        
        for neighbor in graph[current_node]:
            if neighbor not in explored:
                priority = heuristic[neighbor] + graph[current_node][neighbor]  # Menambahkan nilai heuristik dan biaya langkah
                frontier.put(neighbor, priority)  # Menambahkan simpul tetangga ke dalam antrian dengan nilai prioritas A*
        
    print("Simpul tujuan tidak ditemukan!")
    return False  # Mengembalikan False jika simpul tujuan tidak ditemukan


# Daftar heuristik untuk setiap simpul
heuristic = {
    'A': 9,
    'B': 4,
    'C': 2,
    'D': 5,
    'E': 3,
    'S': 7,
    'G': 0
}

# Graf (dalam bentuk daftar kejadian)
graph = {
    'S': {'A': 3, 'E': 2},
    'A': {'B': 3, 'C': 4},
    'B': {'D': 5},
    'C': {'G': 7},
    'D': {'G': 3},
    'E': {'D': 6}
}

# Titik awal dan tujuan
start_node = 'S'
goal_node = 'G'

# Panggil fungsi a_star_search
a_star_search(graph, start_node, goal_node, heuristic)

```

# A* Graph Search:
- A* tree search bekerja dengan baik, kecuali bahwa ia membutuhkan waktu untuk menjelajahi kembali cabang-cabang yang telah dijelajahi. Dengan kata lain, jika node yang sama telah diperluas dua kali di cabang-cabang yang berbeda dari pohon pencarian, pencarian A* dapat menjelajahi kedua cabang tersebut, sehingga membuang-buang waktu
- A* Graph Search, atau secara sederhana Pencarian Graf, menghilangkan batasan ini dengan menambahkan aturan ini: **do not expand the same node more than once.**
- Heuristik. Pencarian graf adalah optimal hanya ketika biaya maju (forward cost) antara dua nodeberurutan A dan B, yang diberikan oleh h(A) - h (B), kurang dari atau sama dengan biaya mundur (backward cost) antara dua node tersebut g(A -> B). Sifat dari heuristik pencarian graf ini disebut **konsistensi**. 

#### Consistency:

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/42f57d60-b1c6-4668-8619-61daea34364c)

#### Contoh:
- **Question**
Use graph searches to find paths from S to G in the following graph. 

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/6c88089f-fb57-4f1f-a0b2-94aeece035aa)

- **Solution & Path**

![image](https://github.com/lab-kcks/Modul_Kecerdasan_Buatan/assets/103870239/51f27854-4561-400c-ae21-a10d3cca5b5b)

#### Kode A* Graph Search dalam Python3
```python3
from queue import PriorityQueue

# Fungsi untuk algoritma A* Graph Search
def a_star_search(graph, start, goal, heuristic):
    frontier = PriorityQueue()  # Antrian prioritas untuk menyimpan simpul yang akan dieksplorasi
    frontier.put((0, start))  # Menambahkan simpul awal ke dalam antrian dengan nilai prioritas 0
    explored = set()  # Set untuk menyimpan simpul yang sudah dieksplorasi
    
    while not frontier.empty():
        _, current_node = frontier.get()  # Mengambil simpul dengan nilai prioritas terendah dari antrian
        
        if current_node == goal:
            print("Simpul tujuan sudah ditemukan!")
            return True  # Mengembalikan True jika simpul tujuan sudah ditemukan
        
        explored.add(current_node)  # Menandai simpul saat ini sebagai sudah dieksplorasi
        
        for neighbor in graph[current_node]:
            cost = graph[current_node][neighbor]  # Biaya langkah dari simpul saat ini ke tetangga
            heuristic_cost = heuristic[neighbor]  # Nilai heuristik dari tetangga
            total_cost = cost + heuristic_cost  # Total biaya yang diperlukan untuk mencapai tetangga
            if neighbor not in explored:
                frontier.put((total_cost, neighbor))  # Menambahkan simpul tetangga ke dalam antrian dengan nilai prioritas total_cost
        
    print("Simpul tujuan tidak ditemukan!")
    return False  # Mengembalikan False jika simpul tujuan tidak ditemukan


# Daftar heuristik untuk setiap simpul
heuristic = {
    'A': 9,
    'B': 4,
    'C': 2,
    'D': 5,
    'E': 3,
    'S': 7,
    'G': 0
}

# Graf (dalam bentuk daftar kejadian)
graph = {
    'S': {'A': 3, 'E': 2},
    'A': {'B': 3, 'C': 4},
    'B': {'D': 5},
    'C': {'G': 7},
    'D': {'G': 3},
    'E': {'D': 6}
}

# Titik awal dan tujuan
start_node = 'S'
goal_node = 'G'

# Panggil fungsi a_star_search
a_star_search(graph, start_node, goal_node, heuristic)

```


# Source
- https://www.geeksforgeeks.org/search-algorithms-in-ai/
- https://www.geeksforgeeks.org/depth-first-search-or-dfs-for-a-graph/
- https://www.geeksforgeeks.org/breadth-first-search-or-bfs-for-a-graph/
- https://www.geeksforgeeks.org/uniform-cost-search-dijkstra-for-large-graphs/
- https://www.geeksforgeeks.org/difference-between-informed-and-uninformed-search-in-ai/
- https://www.geeksforgeeks.org/a-search-algorithm/




