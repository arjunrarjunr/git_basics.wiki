```mermaid
flowchart LR
A["DIRECTORY"]
B["git add .

git add file_name 
"]
C["STAGING AREA"]
D["git commit –m “commit message”"]

E["LOCAL
REPOSITORY"]

F["git push –u origin master"]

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

subgraph STAGING
B
end

subgraph PUSH
F
end

subgraph COMMIT
D
end


A-->STAGING;
STAGING-->C;
C-->COMMIT;
COMMIT-->E;
E-->PUSH;
PUSH-->G;
G-->CLONING;
CLONING-->A;


```

