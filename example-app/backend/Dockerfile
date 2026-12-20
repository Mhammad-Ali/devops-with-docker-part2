# Stage 1: build natively on your Mac's platform, cross-compile for the target
FROM --platform=$BUILDPLATFORM golang:1.16 AS build
ARG TARGETOS
ARG TARGETARCH

WORKDIR /usr/src/app
COPY . .
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build

# Stage 2: the image that actually runs
FROM golang:1.16
WORKDIR /usr/src/app
COPY --from=build /usr/src/app/server .

ENV PORT=8080
EXPOSE 8080

CMD ["./server"]