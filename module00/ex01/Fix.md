app.post('/transfer', secure, (req, res, next) => {
                        |
                       add


function secure(req, res, next) {
    const token = req.headers['authorization'];

    if (!token || token != 'mdp')
        return.res.status(401).json({ error: 'error'});
    else
        return.json({ success: true });
    next()
}