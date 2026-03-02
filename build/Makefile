MAIN_TEX=presentacion
BUILD_DIR=build

all:
	$(info Ejecuta make con el target 'unix' o 'win' según tu sistema operativo.)

unix:
	mkdir -p $(BUILD_DIR)
	cp -rv $$(ls -A | grep -vwE "build|.git") build
	-cd $(BUILD_DIR) && pdflatex -interaction nonstopmode -file-line-error $(MAIN_TEX).tex
	cd $(BUILD_DIR) && pdflatex -interaction nonstopmode -file-line-error $(MAIN_TEX).tex
	cp $(BUILD_DIR)/$(MAIN_TEX).pdf ./$(MAIN_TEX).pdf

win:
	@echo off
	powershell -Command "& {\
	$$BuildDir = '$(BUILD_DIR)'; \
	$$MainTex = '$(MAIN_TEX)'; \
	If (-Not (Test-Path -Path $$BuildDir)) { New-Item -ItemType Directory -Path $$BuildDir }; \
	Get-ChildItem -Path . -Exclude $$BuildDir, '.git' | Copy-Item -Destination $$BuildDir -Recurse -Force; \
	Set-Location -Path $$BuildDir; \
	pdflatex -interaction nonstopmode -file-line-error \"$$MainTex.tex\"; \
	pdflatex -interaction nonstopmode -file-line-error \"$$MainTex.tex\"; \
	Set-Location -Path ..; \
	Copy-Item -Path \"$$BuildDir\$$MainTex.pdf\" -Destination \".\$$MainTex.pdf\" -Force; \
	}"

clean:
	$(info Ejecuta make con el target 'clean-unix' o 'clean-win' según tu sistema operativo.)

clean-unix:
	rm -rf $(BUILD_DIR)

clean-win:
	cmd /c rd /s /q $(BUILD_DIR)
