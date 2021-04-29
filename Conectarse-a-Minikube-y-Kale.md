Una vez que este levantada la instancia y te hayas conectado con ssh a la instancia. 
Muévete al usuario root con las siguientes instrucciones:

```
sudo su
```

Escribe la contraseña para tu usuario

```
cd ../admin
```

## Minikube

Y para iniciar minikube:

```
minikube start --driver=none
```

## Kubeflow

Para lanzar kubeflow:

```
cd /opt/kf-educate && /root/kfctl apply -V -f kfctl_k8s_istio.v1.0.2.yaml
```

Después de 3 minutos revisa

```
kubectl get pods -n kubeflow
```

* Todos los status deberían estar en Running y uno en Complete

Para acceder a la interfaz de usuario de kubeflow:

```
export INGRESS_HOST=$(minikube ip)
export INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="http2")].nodePort}')
```

Para saber qué puerto es:
```
echo $INGRESS_PORT
```

(lo más probable es que sea 31380)
* Recuerda habilitar este puerto en tu Security Group

Y ahora abre en tu navegador:

```
http://<ipv4 of ec2 instance>:$INGRESS_PORT
```

## Para utilizar el paquete MEX:

Escribe en la instancia:

```
MEX_URL=https://raw.githubusercontent.com/optimizacion-2-2021-1-gh-classroom/practica-2-primera-parte-caroacostatovany/master/deployments/minikube
MEX_PV=hostpath-pv
MEX_PVC=hostpath-pvc

kubectl create -f $MEX_URL/hostpath_pv/$MEX_PV.yaml
kubectl create -f $MEX_URL/hostpath_pv/$MEX_PVC.yaml
```

## Para lanzar via kale y ejecutar un pipeline con kubleflow:

```
MEX_LOAD_BALANCER_SERVICE=loadbalancer-mex-0.1-hostpath-pv
MEX_PV=hostpath-pv
MEX_PVC=hostpath-pvc
MEX_JUPYTERLAB_SERVICE=jupyterlab-mex-0.1-hostpath-pv
MEX_URL=https://raw.githubusercontent.com/optimizacion-2-2021-1-gh-classroom/practica-2-primera-parte-caroacostatovany/master/deployments/minikube/
```

Ejecuta:
```
kubectl create -f $MEX_URL/hostpath_pv/$MEX_PV.yaml
kubectl create -f $MEX_URL/hostpath_pv/$MEX_PVC.yaml
kubectl create -f $MEX_URL/hostpath_pv/$MEX_LOAD_BALANCER_SERVICE.yaml
kubectl create -f $MEX_URL/hostpath_pv/$MEX_JUPYTERLAB_SERVICE.yaml
```

Revisa:

```
kubectl get pods -n kubeflow
```

Y después de 3 min ve a:
```
http://<ipv4 of ec2 instance>:30001/mexurl
```

* Recuerda habilitar el puerto 30001 en tu Security Group