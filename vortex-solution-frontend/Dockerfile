FROM node:22-alpine AS build
ARG c=production
WORKDIR /app
COPY ./vortex-solution-frontend/package*.json ./vortex-solution-frontend/
RUN cd vortex-solution-frontend && npm ci
COPY ./vortex-solution-frontend ./vortex-solution-frontend
RUN cd vortex-solution-frontend && npx ng build -c $c

FROM nginx:alpine
COPY --from=build /app/vortex-solution-frontend/dist/vortex-solution-frontend/browser /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]