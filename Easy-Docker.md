# Overview



- `brew install colima` (Colima runs docker on Mac. Other option is to use Docker desktop)
- `colima start`
- Create a `Dockerfile` at the root of the repository with the below code

```docker
# syntax=docker/dockerfile:1
   
FROM python
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["python", "main.py"]
```

- Create a `main.py` file at the root of the repository with the below code

```python
print('Hello, World!')
```

- `docker run -it` (run docker in interactive terminal mode)
- `docker ps` (get the container-id)
- `docker stop <container-id>` 

# References
- [Colima install](https://github.com/abiosoft/colima/blob/main/docs/INSTALL.md)
- [Docker getting started](https://docs.docker.com/get-started/)
