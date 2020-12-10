Ok, so having metrics coming out Flower/Celery is a tall order. Not really a straight solution. This is just a list of ideas of what is possible, but hard to figure out which solution we should adapt to our use case.

**Prometheus**

Seems by far the most popular solution. There is a Celery exporter that is maintained by 1 or 2 developers. Not great, but because it's a minor component perhaps ok.
- https://github.com/OvalMoney/celery-exporter

This is some generic explanation of how Celery may work with Prometheus:
- https://itnext.io/prometheus-monitoring-for-celery-workers-655d089dbd59
- https://stackoverflow.com/questions/50807219/what-tools-are-best-for-monitoring-celery-tasks-besides-flower

And here are AWS blogposts on how they support Prometheus exporters: (not sure if the celery one is compatible though)
- https://aws.amazon.com/blogs/containers/amazon-cloudwatch-prometheus-metrics-ga/
- https://aws.amazon.com/blogs/containers/using-prometheus-metrics-in-amazon-cloudwatch/

**Grafana**

There are some plugins for Grafana, but they seem dead development wise. Perhaps because they are just plugins that is ok.
- https://grafana.com/grafana/dashboards/9970
- https://grafana.com/grafana/dashboards/9610

Another way is to play it through something called Bucky. Seems poorly maintained.
- https://medium.com/meilleursagents-engineering/how-we-monitor-asynchronous-tasks-da25728173d6

**Tweaking Flower dashboard output:**

This is a nice blogpost on how to read the Flower dashboard and be aware about some gotchas
- https://www.distributedpython.com/2018/10/13/flower-docker/
