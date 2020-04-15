```Matlab

# basic operations
1(+-*/^1)1 --> ans= 2,0,1,1,1  
1==2 --> ans = 0 (logic) %false  
1~=2 --> ans = 1 (logic) %true  
1&&0 --> ans = 0 (logic) %false  
1||0 --> ans = 1 (logic) %true  

a=1; %semicolon supressing output  
a --> a=1
b='hi';
b --> b=hi
c=(1>=0);
c --> c = 1
a=pi;
disp(sprintf('2 decimals: %0.2f',a)) --> 2 decimals: 3.14
disp(sprintf('6 decimals: %0.6f',a)) --> 6 decimals: 3.141593

format long 
a 
--> a=3.141592653589793

format short
a
--> a=3.1416

a=[1 2;3 4;5 6]
--> a = 1 2
        3 4
        5 6
v=1:0.2:2 % start from 1, increment by 0.2, end at 2
--> v = 1 1.2 1.4 1.6 1.8 2
v=1:6
--> v = 1 2 3 4 5 6

ones(2,3) % 2x3 matrix with all values = 1
c = 2*ones(2,3) % 2x3 matrix with all values  = 2
zeros(2,3)% all zero
rand(2,3) % random distribution 0-1
randn(1,3) % random normal distribution 
hist(randn(1,10000), 500) % histograms of nornal distribution with 500 segments

eye(4) % 4x4 identity matrix

# moving data around
a=[1 2;3 4;5 6];
size(a) = [3 2]
size(a,1) = 3 %size of row
size(a,2) = 2 %size of column
length(a) = 3 %longest of row or column
load('featuresX.dat') == load featuresX.dat %load files
who %showing all variables in the scope
whos %showing details of those variables
save hello.mat a %save a in the file hello.mat
save hello.txt a -ascii %save as txt (ASCII)
a(2,:) or a(:,2) --> all elements in second row/column % ':' means every element along that column/row
a([1 3],:) --> all element along first and thrid row with all columns
a = [a,[1; 3; 5]] % append another column on the right
a = [a; [1 2 3]] % append antoher row on the bottom
a(:) %put all element of a into a single vector
b = [12 13;14 15;16 17]
c = [a b] / c = [a:b] &concatenated of a and b into c

# computing on data
a = [1 2;3 4;5 6]
b = [7 8;9 10]
a*b = 25    28
      57    64
      89   100
a = 2*ones(2)
a.*b = 14 16
       18 20 %'.'operates individual element
1./a = 0.5 0.5
       0.5 0.5
log(a) % log 
exp(a) % e^a.
-a % negative a
abs(a) % absolut value a
a' % a transpose
max(a) = [5 6]
[value, index] = max(a)-->[3 3]
find (a<3) -->[1; 2]
magic(3) % 3x3 matrix with 1-9  
sum(a) % sum up each element
prod(a) % product of each element
floor(a) % round down each element 
ceil(a) % round up to nearest integer
max(a,[],1) % max per row
max(a,[],2) % max per column
a = magic(3)
sum(sum(a.*eye(3) % sum up diagonal element
sum(sum(a.*flipud(eye(3)))) % sum up reversed diagonal element
pinv(a) % inverse a matrix
pinv(a)*a --> eye(3)

#vectoriation 

#Load file
load('xxx.mat'); %load file that save as matlab matrix

```