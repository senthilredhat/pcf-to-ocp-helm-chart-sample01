FROM python:3

RUN echo {{ .Values.manifest.name }}
RUN echo {{ (index .Values.manifest.processes 0).type }}
