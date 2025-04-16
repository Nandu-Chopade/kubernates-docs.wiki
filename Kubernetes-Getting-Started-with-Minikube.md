<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Kubernetes Getting Started with Minikube</h1>
<p>This document provides a step-by-step guide to deploying a basic NGINX application using Minikube on a local Kubernetes cluster.</p>
<hr>
<h2>✨ Prerequisites</h2>
<p>Make sure the following are installed on your system:</p>
<ul>
<li>
<p>Docker</p>
</li>
<li>
<p>Minikube (added to system PATH)</p>
</li>
<li>
<p>kubectl (Kubernetes CLI)</p>
</li>
</ul>
<hr>
<h2>🚀 Step 1: Start Minikube Cluster</h2>
<p>Start your Minikube cluster using the following command:</p>
<pre><code class="language-bash">minikube start
</code></pre>
<p>Check if the node is running:</p>
<pre><code class="language-bash">kubectl get nodes
</code></pre>
<hr>
<h2>📦 Step 2: Deploy NGINX App</h2>
<p>Create a deployment using the NGINX image:</p>
<pre><code class="language-bash">kubectl create deployment hello-nginx --image=nginx
</code></pre>
<p>Verify that the pod is running:</p>
<pre><code class="language-bash">kubectl get pods
</code></pre>
<hr>
<h2>🌐 Step 3: Expose the Deployment</h2>
<p>Expose the deployment so it is accessible externally:</p>
<pre><code class="language-bash">kubectl expose deployment hello-nginx --type=NodePort --port=80
</code></pre>
<p>Check all resources:</p>
<pre><code class="language-bash">kubectl get all
</code></pre>
<hr>
<h2>🔍 Step 4: Access the Application</h2>
<p>Open the deployed NGINX app in your browser:</p>
<pre><code class="language-bash">minikube service hello-nginx
</code></pre>
<p>This command will open the service URL in your default web browser.</p>
<hr>
<h2>📃 Useful Commands</h2>

Command | Description
-- | --
kubectl get all | Lists all Kubernetes resources
kubectl delete deployment hello-nginx | Deletes the deployment
kubectl delete service hello-nginx | Deletes the exposed service
kubectl describe pod <pod-name> | Shows detailed information about a pod


<hr>
<h2>✅ Summary</h2>
<p>You have successfully:</p>
<ul>
<li>
<p>Set up a local Kubernetes cluster using Minikube</p>
</li>
<li>
<p>Deployed a containerized NGINX application</p>
</li>
<li>
<p>Exposed the application using a NodePort service</p>
</li>
<li>
<p>Accessed the application from your local machine</p>
</li>
</ul>
<hr>
<h2>⏭️ Next Steps</h2>
<ul>
<li>
<p>Create deployments and services using YAML</p>
</li>
<li>
<p>Learn about ConfigMaps, Secrets, and Volumes</p>
</li>
<li>
<p>Scale deployments and manage</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>