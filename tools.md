# Proxies

mitmproxy

~~~
~/.mitmproxy/config.yaml

console_pallete: solarized_dark
http2: false
anticache: true
~~~

Example Script

~~~python
from mitmproxy import ctx

to_replace = br'''match(/^abc$/)'''

sub = br'match(/.*/)'

def response(flow):
    ctx.log.info(flow.request.path)
    if flow.request.path == '/example_path':
        #flow.response.content = flow.response.content.replace(to_replace, sub)
        ctx.log.info('bla!')
        ctx.log.info('hello hi {}'.format(flow.request.path))
~~~

# Crypto utils

- [ctmg](https://git.zx2c4.com/ctmg/about/) -- manage encrypted disk images
- [pass](https://www.passwordstore.org/) -- password manager

# Provers

**Installing Isabelle**

I have had intermittent problems with the main TUM site, so I would go with Cambridge.

- [alt Cambridge site](https://www.cl.cam.ac.uk/research/hvg/Isabelle/dist/)
- [main TUM site](https://isabelle.in.tum.de/)

sha256sums
- Isabelle2016-1_dmg.tar.gz: `3c48ab1655a5a77962fe2583776c1ab949b1dffe1f092bf118559a9624a3aae7`
- Isabelle2016-1.dmg: `99669bf27bff93be4f860993883848c49a007308ef69b363954a8c2feaa1a314`
- Isabelle2017.dmg: `cb22a2a89142d1421726a08b2f6bbc96be41e3768e37191ddff18a13d3788fab`

Also, for the proof archive, see [using AFP](https://www.isa-afp.org/using.html)

Note that the version from Isabelle2017.dmg cb22a2... raises an error when you open some GUI panels because it is missing a jar file. You can copy it over from Isabelle2016-1 with the following command, assuming the apps are in the same directory:

~~~sh
cp ./Isabelle2016-1.app/Contents/Resources/Isabelle2016-1/src/Tools/jEdit/dist/jars/idea-icons.jar \
   ./Isabelle2017.app/Contents/Resources/Isabelle2017/src/Tools/jEdit/dist/jEdit/jars/idea-icons.jar
~~~ 