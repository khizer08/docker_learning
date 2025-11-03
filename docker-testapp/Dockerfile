FROM node 

ENV MONGO_DB_USERNAME=admin MONGO_DB_PWD=qwerty

RUN mkdir -p testapp

COPY . /DOCKER_LEARNING

RUN npm install

CMD ["node","/DOCKER_LEARNING/server.js"]