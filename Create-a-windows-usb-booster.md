Download Window ISO and click the ISO file

rsync -av --exclude='sources/install.wim' /Volumes/CCCOMA_<Your ISO Name>/ /Volumes/<Your USB drive Name>/

wimlib-imagex split /Volumes/CCCOMA_<Your ISO Name>/sources/install.wim /Volumes/<Your USB drive Name>/sources/install.swm 4000