def floyd_warshall(n, edges):
    # Initialize distance matrix
    dist = [[float('inf')] * n for _ in range(n)]
    
    # Distance from vertex to itself is 0
    for i in range(n):
        dist[i][i] = 0
    
    # Set initial edge weights
    for u, v, w in edges:
        dist[u][v] = w
    
    # Main algorithm
    for k in range(n):
        for i in range(n):
            for j in range(n):
                if dist[i][k] + dist[k][j] < dist[i][j]:
                    dist[i][j] = dist[i][k] + dist[k][j]
    
    # Detect negative cycles
    for i in range(n):
        if dist[i][i] < 0:
            print("Negative cycle detected!")
            return None

    return dist

floyd warshalls algorithm is used to find the shortest distance between all nodes in a graph



