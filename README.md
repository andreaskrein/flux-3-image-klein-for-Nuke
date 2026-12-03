![Nuke](https://img.shields.io/badge/Nuke-17.1v2-F5B335?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.11.11-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.7.1-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)

# FLUX 3 Image Klein for Nuke
## Dependency-free image editing at 1024x1024px
Experimental implementation of Flux 3 Image Klein for Nuke Inference

### Installation
1. Clone, or download and unzip the repo.
2. Models not included. Get the text encoder [Qwen 3 VL](https://huggingface.co/andreaskrein/qwen-3-vl/resolve/main/text_encoder.cat),   
and the Flux 3 Image Klein [image encoder](https://huggingface.co/andreaskrein/flux-3-image-klein/resolve/main/image_encoder.cat), [decoder](https://huggingface.co/andreaskrein/flux-3-image-klein/resolve/main/image_decoder.cat), and [sampler](https://huggingface.co/andreaskrein/flux-3-image-klein/resolve/main/sampler.cat). 
3. Put all files into the same directory. There is no installation necessary,   
the example script works as long as it is beside the runtime files.   

![FLUX3](https://raw.githubusercontent.com/andreaskrein/andreaskrein.github.io/master/assets/flux-3-image-klein-for-Nuke.png)
> [!NOTE]
> The minimum hardware requirements are 64GB RAM and 24GB VRAM on GPU setups, or 64GB unified RAM
### Notice
This FLUX Model is licensed by Black Forest Labs Inc. under the FLUX Kommunity License. Copyright Black Forest Labs Inc. IN NO EVENT SHALL BLACK FOREST LABS INC. BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH USE OF THIS MODEL.
