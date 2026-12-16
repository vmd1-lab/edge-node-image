# Cross-compiles on the build host, so no emulation is needed for the other architecture.
FROM --platform=$BUILDPLATFORM golang:1.26-trixie AS build
ARG TARGETARCH
ARG KUBECTL_VERSION=v1.35.5
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 GOARCH=${TARGETARCH} go build -trimpath -o /out/nodectl ./cmd/nodectl \
 && curl -fsSLo /out/kubectl "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl" \
 && echo "$(curl -fsSL "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl.sha256")  /out/kubectl" | sha256sum -c \
 && chmod 0755 /out/kubectl

FROM gcr.io/distroless/static-debian13:nonroot
COPY --from=build /out/nodectl /out/kubectl /usr/local/bin/
ENTRYPOINT ["/usr/local/bin/nodectl"]
