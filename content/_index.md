---
title: 'fluentbit'
description: 'Collect, process, and route logs, metrics, and traces with Fluent Bit, a fast, lightweight telemetry agent with native OpenTelemetry support.'
hero:
  enabled: true
  position: 1
  heading: |
   Collect, process, and route
   your telemetry.
  tag: "Open source · CNCF graduated"
  subHeading: |
   Bring logs, metrics, and traces together in a fast, lightweight agent. Transform your data and send it to the backends you choose, with native OpenTelemetry support.
  buttons:
    - btnText: Get started
      btnUrl: "https://docs.fluentbit.io/manual/getting-started/quickstart"
    - btnText: How it works
      btnUrl: "/how-it-works/"
      secondary: true
  noteText: Read release notes ↗
  image: "/images/hero.svg"
  imageAlt: "Fluent Bit connects telemetry sources to destinations including OpenTelemetry, Kafka, Splunk, and Amazon S3."
howitworks:
  enabled: true
  position: 5
  image: /images/how-back.svg
  btnText: Read how it works
  btnUrl: "/how-it-works/"
  otelLabel: OpenTelemetry
  otelHeading: OpenTelemetry-native, built for real-world pipelines
  subInfo: |
   Fluent Bit provides native OpenTelemetry support through OTLP ingestion and delivery, while operating efficiently across hybrid environments. As a high-performance data plane, it moves, processes, and routes telemetry data at scale across logs, metrics, and traces.
  info: Built for practical routing, enrichment, and delivery across modern environments
  lists:
  - Native OTLP ingestion and delivery for modern telemetry pipelines
  - Efficient routing across hybrid, cloud, and on-prem environments
  - High-performance processing across logs, metrics, and traces
  - Built-in enrichment, buffering, and stream processing capabilities
brand:
  enabled: true
  position: 2
  heading: Trusted by some of the world’s largest and most complex organizations
  subHeading:
performance:
  enabled: true
  position: 3
  sectionId: "performance"
  heading: Designed with performance in mind
  subHeading: |
   A robust, lightweight, and portable architecture for high throughput with low CPU and memory usage from any data source to any destination.
  lists:
  - heading: Scalable
    icon: /images/scalable.svg
    description: Proven across distributed cloud and container environments. Highly available with I/O handlers to store data for disaster recovery.
    heightlightText: "> 1pb data throughput across thousands of sources and destinations daily"
  - heading: Flexible
    icon: /images/flexible.svg
    description: Granular management of data parsing and routing.  Filtering and enrichment to optimize security and minimize cost.
    heightlightText: "> 1 Billion sources managed by Fluent Bit - from IoT Devices to Windows and Linux servers."
  - heading: Efficient
    icon: /images/efficient.svg
    description: "Lightweight, asynchronous design optimizes resource usage: CPU, memory, disk I/O, network. No more OOM errors!"
    heightlightText: "~ 450kb minimal footprint maximizes asset support. Zero external dependencies."
  - heading: Extensible
    icon: /images/extensible.svg
    description: "Integration with all your technology - cloud native services, containers, streaming processors, and data backends."
    heightlightText: "Over 100 built-in plugins for inputs, filters, analytics tools and outputs."
ctaBoxed:
  enabled: true
  position: 4
  image: /images/cloun-native.svg
  imageAlt: "Cloud Native Computing Foundation"
  gitUser: "fluent"
  gitRepo: "fluent-bit/"
  text: "Fluent Bit is a CNCF graduated project under the Fluent organization."
  highlightText: "We are part of a large open source community. No vendor lock-in."
highPerformance:
  enabled: false
  position: 5
  heading: High Performance at Low Cost
  subHeading: High throughput with low CPU and Memory usage. It's written in C language and has a pluggable architecture supporting more than 70 extensions for inputs, filters and outputs.
  lists:
  - heading: Deployments per Year
    align: left
    description: Pull status through the time
    image: /images/deployments-per-year.svg
    imagePosition: 2
  - heading: Enrich data
    align: center
    description: Add context to reduce <br> time for analytics
    image: /images/enrich-data.svg
    imagePosition:
  - heading: Reduce Cost
    align: center
    description: Filter out data from <br> expensive backends
    image: /images/reduce-cost.svg
    imagePosition:
  - heading: Tested at 100K /s <br> at 125 MB/s.
    align: center
    description: Check out our benchmarks"
    image: /images/tested.svg
    imagePosition:
  - heading: Format
    align: left
    description: Add structure to make data <br> more useful
    image: /images/format.svg
    imagePosition: 2
  - heading: Neutrality
    align: left
    description: Decrease dependency on single vendor
    image: /images/neutrality.svg
    imagePosition:
testimonials:
  enabled: false
  position: 5
  heading: Our Reviews
  subHeading:
features:
  enabled: true
  position: 5
  heading: The Fluent Bit Advantage
  subHeading: |
   Fluent Bit is purpose built for high scale data observability in any dynamic, distributed environment
  lists: true
cta:
  enabled: true
  position: 6
  image: "/images/cta.png"
  heading: Stay Updated
  subHeading:  Leave your email and get connected with our lastest news, relases and more.
---
