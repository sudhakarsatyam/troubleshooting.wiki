Drain and evict all the pods for maintenance activity

kubectl drain node01 --force --ignore-daemonsets --delete-local-data

Bring the node after update or any maintenance activity 

kubectl uncordon  node01