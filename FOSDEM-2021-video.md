## The rough plan
![rough setup plan](https://raw.githubusercontent.com/FOSDEM/video/master/graph/fosdem2021_video_setup.png)

## Production and scaling
### Dimensioning

Vasil's recommendation is 4 threads for voctomix
- test vm's with 4 or more reserved threads

### Guidelines
- We deploy on Debian stable.
- We use official Debian packages as much as possible. If we need something upstreamed, that can be looked at.
- We use ansible for deployment.