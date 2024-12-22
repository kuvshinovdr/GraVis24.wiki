# Описание алгоритма

Алгоритм Беллмана — Форда вычисляет во взвешенном графе кратчайшие пути от одной вершины до всех остальных. Он подходит для работы с графами, имеющими ребра с отрицательным весом. В связи с этим алгоритм Беллмана — Форда не применим к графам, имеющим отрицательные циклы, но он позволяет определить наличие таковых.

# Псевдокод

#include <iostream>
#define inf 100000
using namespace std;

struct Edges {
int u, v, w     };
const int Vmax=1000;
const int Emax=Vmax*(Vmax-1)/2;
int i, j, n, e, start;
Edges edge[Emax];
int d[Vmax];
void bellman_ford(int n, int s){
int i, j;
for (i=0; i<n; i++) d[i]=inf;
d[s]=0;
for (i=0; i<n-1; i++)
		for (j=0; j<e; j++)
			if (d[edge[j].v]+edge[j].w<d[edge[j].u])
					d[edge[j].u]=d[edge[j].v]+edge[j].w;
	for (i=0; i<n; i++) if (d[i]==inf)
			cout<<endl<<start<<"->"<<i+1<<"="<<"Not";
		   else cout<<endl<<start<<"->"<<i+1<<"="<<d[i];
}
int main()
{
	setlocale(LC_ALL, "Rus");
	int w;
	cout<<"Количество вершин > " ;
	cin>>n;
	e=0;
for (i=0; i<n; i++;
		for (j=0; j<n; j++)
{
			cout<<"Вес "<<i+1<<"->"<<j+1<<" > ";
			cin>>w;
			if (w!=0)
{	
	edge[e].v=i;
	edge[e].u=j;
	edge[e].w=w;
	e++;
			}
		}
cout<<"Стартовая вершина > ";
cin>>start;
cout<<"Список кратчайших путей: ";
bellman_ford(n, start-1);
system("pause>>void");
}



# Сложность 

Инициализация занимает Θ(V) времени, каждый из |V|−1 проходов требует Θ(E) времени, обход по всем ребрам для проверки наличия отрицательного цикла занимает O(E) времени. Значит алгоритм Беллмана-Форда работает за O(VE) времени, где V - число вершин, E - число ребер.






