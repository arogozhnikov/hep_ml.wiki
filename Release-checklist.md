0. nosetests tests
1. `hep_ml.__version__`
2. setup.py version
2. activate `venv` with local installation
3. `. builddocs.sh` will publish new version of docs
3. push everything 
4. prerelease version
4. checkout github version, change to venv with this version, nosetests tests, test all notebooks
5. `. publish.sh`
6. add tags to documentation and to master