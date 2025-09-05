
for i in {1..100}; do    curl -s --local-port $((20000+i)) http://localhost:49800/; done
`
kubectl -n playbook run tmp --rm -i --tty --image=busybox -- sh

for i in $(seq 1 100); do wget -qO- http://nginx.playbook.svc.cluster.local; done
`