GIT_REV = $(shell git rev-parse --short=16 HEAD)
/tmp/container.sif: container.def
	apptainer build -F --fakeroot --ignore-subuid --build-arg GIT_REV=$(GIT_REV) /tmp/container.sif container.def

.PHONY: clean
clean:
	rm -f /tmp/*container.sif
