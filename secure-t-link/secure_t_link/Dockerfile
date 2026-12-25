FROM alpine:3.22
RUN apk add --no-cache nodejs ffmpeg ca-certificates tzdata
COPY link.mjs /app/link.mjs
ENV NODE_ENV=production
CMD ["node", "--max-old-space-size=384", "/app/link.mjs"]
