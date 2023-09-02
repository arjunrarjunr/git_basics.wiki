```mermaid
flowchart LR
A["DIRECTORY"]
B[" STAGING

git add .

git add file_name 
"]
C["STAGING AREA"]
D["COMMIT

git commit –m “commit message”"]

E["LOCAL
REPOSITORY"]

F["PUSH
git push –u origin master"]

G["REMOTE
REPOSITORY"]

H["git init"]

I["Cloning Local repo from remote repo
git clone git@github.com:user_name/repo_name.git"]

subgraph CLONING
I
end

subgraph Creating Local repository
H
end

A-->H;
H-->E;
A-->B;
B-->C;
C-->D;
D-->E;
E-->F;
F-->G;
G-->I;
I-->A;


```

