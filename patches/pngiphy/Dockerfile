FROM golang:latest

# Setup environment variables
ENV PORT=5000
ENV FLAG=TEST_ONLY
ENV APP_HOST=localhost

WORKDIR /app

RUN apt update && apt install -y unzip wget chromium chromium-driver nginx

# Setup nginx
RUN mkdir -p /var/cache/nginx
RUN mkdir -p /etc/nginx/conf.d
RUN rm /etc/nginx/sites-available/default
RUN rm /etc/nginx/sites-enabled/default
COPY nginx.conf /etc/nginx/conf.d

# Use the ChromeDriver installed alongside Chromium
RUN ln -s /usr/bin/chromedriver /app/chromedriver

COPY src/ .

# Download all dependencies. Dependencies will be cached if the go.mod and go.sum files are not changed
RUN go mod download

EXPOSE 80

CMD ["sh", "-c", "service nginx start && go run main.go"]
